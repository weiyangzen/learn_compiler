# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_span.c

Source group: `group-002544-968470bed118`
Grouped report: `Docs/researches/groups/group-002544-968470bed118_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_span.c`
- Purpose: manages SPAN/mirroring destination allocation and binding for Prestera flow rules.
- Important symbols: `struct prestera_span_entry` tracks destination port, reference count, and hardware SPAN ID; `prestera_span_get/put()` wraps `prestera_hw_span_get/release`; `prestera_span_rule_add/del()` binds/unbinds mirror state to a `prestera_flow_block_binding`.
- Dependencies: driver-local flow binding structure, switch object, list/refcount helpers, and hardware SPAN APIs.
- Integration role: deduplicates mirror destinations so multiple rules targeting the same destination port share one hardware SPAN ID until the last user releases it.
- Risks: `prestera_span_put()` returns a HW release error without deleting software state, so caller-visible failure can leave bindings still present; lookup is linear over a single list; there is no explicit locking in visible code, so serialization must come from callers.
- Study notes: the state model is simple: one global list per switch, keyed either by destination port or by SPAN ID depending on operation.
