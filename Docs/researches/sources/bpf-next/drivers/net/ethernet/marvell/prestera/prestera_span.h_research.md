# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_span.h

Source group: `group-002544-968470bed118`
Grouped report: `Docs/researches/groups/group-002544-968470bed118_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_span.h`
- Purpose: header for SPAN subsystem lifecycle and rule operations.
- Important symbols: `PRESTERA_SPAN_INVALID_ID` sentinel and APIs for init/fini plus add/del rule.
- Dependencies: forward declarations for `prestera_port`, `prestera_switch`, and `prestera_flow_block_binding`; includes `pkt_cls.h` for classifier-related types used elsewhere.
- Integration role: exposes the mirror-control surface to flow/switchdev code without leaking implementation structs.
- Risks: `PRESTERA_SPAN_INVALID_ID` is `-1` while rule code stores it in `binding->span_id`; correctness depends on that field’s signedness/width in unseen code.
- Study notes: intentionally tiny surface; all reference management is internal to `prestera_span.c`.
