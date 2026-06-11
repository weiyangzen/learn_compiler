# Research: sources/bpf-next/drivers/net/fddi/skfp/queue.c

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/queue.c`
Purpose: simple event queue implementation for dispatching SMT subsystem events and timer expirations.

- Important symbols/functions: `ev_init`, `queue_event`, `timer_event`, `ev_dispatcher`, `smt_online`.
- Dependencies: `smc->q.ev_queue/ev_get/ev_put` storage, event class constants (`EVENT_ECM`, `EVENT_CFM`, `EVENT_RMT`, `EVENT_SMT`, `EVENT_PCMA`), and target state-machine entry points (`ecm`, `cfm`, `rmt`, `smt_event`, `pcm`).
- Integration role: this is the coordination hub tying timer callbacks, interrupt-triggered events, and state machines together. Most subsystem code queues events instead of executing deep transitions inline.
- Risks: overflow handling only logs an error when `ev_put` catches `ev_get`; it does not prevent overwrite. There is no locking in this file, so correctness depends on external serialization assumptions.
- Study notes: `ev_dispatcher` updates `ev_get` after each event specifically so `queue_event` can detect overruns; that detail matters for understanding queue safety.
