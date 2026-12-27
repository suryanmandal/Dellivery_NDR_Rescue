# Architecture — Dellivery NDR Rescue

Full requirement docs live in [`Requirement/`](Requirement/) (PRD, Architecture,
Rules, Phases, Design, Memory); discovery note in [`docs/discovery.md`](docs/discovery.md).

## Diagram

```
                 poll (paginated, 50/page)        ┌────────────────────────┐
  ┌──────────┐  ───────────────────────────────▶  │  Agent orchestrator    │
  │   TMS    │                                      │  lib/handlers.js       │
  │ sandbox  │  ◀───────────────────────────────   │  lib/agent.js          │
  └──────────┘   idempotent write-back              └───────┬────────────────┘
       ▲            (reattempt / address /                  │
       │             prepaid / RTO / opt-out)               ▼
       │                                            WhatsApp-style web chat
       │                                            (customer, EN/Hinglish/
       │                                             Hindi/Tamil)
       │                                                    │
       └────────────  ops console (public/index.html)  ◀────┘
                      live list · filters · conversation view
                      human takeover · metrics · timeline
```

Eval hooks (exact contract, `EVAL_HOOKS_ENABLED=true`):
`POST /api/eval/conversations` and `POST /api/eval/conversations/{id}/messages`.

## Components

| Component | File | Responsibility |
|---|---|---|
| TMS client | `lib/tms.js` | Pagination, ≤28 req/min rate limiting, exponential backoff + jitter, 429 `Retry-After`, deterministic `Idempotency-Key` per logical write, verify-after-ambiguous-write (read shipment back before retrying), pre-write dedupe |
| Conversation agent | `lib/agent.js` | Language detection (EN/Hinglish/Hindi/Tamil incl. scripts), reason-specific openers, intent order STOP → abuse → discount → off-topic → refusal → address → prepaid → slot, structured outcome extraction, confirm-back, one reminder, per-brand config |
| Safety | `lib/safety.js` | PII masking for logs/prompts, false-promise guard on outgoing text |
| Store | `lib/store.js` | Conversation state, per-shipment timeline, ops metrics, demo seed |
| Handlers | `lib/handlers.js` | Eval hooks, ops actions (load live, start, reminder, takeover, human send), customer chat |
| Transports | `api/*`, `server.js` | Vercel serverless functions in production; identical local Node server for dev |
| UI | `public/index.html` | Clean white ops console + WhatsApp-style chat, zero dependencies |

## Data model

- **Conversation**: `id, awb, ndrId, brand, reason, customerName, phone (masked in views),
  city, pincode, codAmount, lang, status (queued|contacted|resolved|human|opted_out|closed_abuse),
  outcome, pending, humanTakeover, reminded, customerReplied, messages[], timeline[],
  createdAt, contactedAt, resolvedAt`. The TMS is the system of record for outcomes;
  conversation state is in-memory for the pilot, and eval conversation ids carry an
  encoded context so a turn survives a serverless instance recycle.
- **Outcome** (structured, exactly one written to TMS): `reattempt {date, slot}` ·
  `address_update {line1, landmark, city, pincode}` · `prepaid` · `rto` · `opt_out` ·
  `close_politely` (no write-back).
- **Timeline event**: `{type, detail, at}` append-only per shipment
  (`ndr_received, message_sent/received, intent, validation, guardrail, tms_write,
  tms_write_failed, reminder_sent, human_takeover, outcome, confirmed`).
- **Metrics**: contacted, resolved, rescued + rescued %, RTO count, opt-outs,
  awaiting reply, median time-to-resolve, cost per rescued shipment (₹0.00),
  estimated RTO saving at ₹175/avoided return.

## Trade-offs

1. **Deterministic agent, no third-party LLM.** Legal said no phone numbers/addresses
   in third-party AI logs; a rule-based multilingual agent keeps PII in-system, is
   auditable, reproducible under automated eval, and costs ~₹0 per rescued shipment.
   Cost: narrower language coverage than an LLM — mitigated by intent dictionaries
   across four languages and a fallback menu; an LLM layer can sit behind the same
   intent/outcome contract later, with PII masked before any prompt.
2. **Polling over webhook.** The kick-off said the webhook drops events; polling the
   paginated feed is the reliable ingestion path (webhook can be added as a latency
   optimisation with polling reconciliation).
3. **Immediate write + confirm-back for re-attempt/address/prepaid; confirm-first for
   RTO.** A lost TMS response must never double-book: deterministic idempotency keys,
   pre-write dedupe, and read-back verification. RTO is destructive, so it waits for
   an explicit customer confirmation. Slot corrections write a new booking and the
   final TMS state is what the customer last confirmed.
4. **Zero runtime dependencies, Vercel functions + static UI.** Nothing to install,
   fast cold starts, free-tier friendly, works without the builder present.
   Cost: in-memory conversation state — production would move it to Postgres/Redis
   and add real WhatsApp Business API + voice fallback for no-replies.
5. **One reminder, then ops.** Matches the client's anti-spam rule; no-reply
   shipments surface in the console instead of being messaged repeatedly.
