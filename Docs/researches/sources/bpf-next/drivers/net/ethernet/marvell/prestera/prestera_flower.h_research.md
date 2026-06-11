# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flower.h

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flower.h`
- Purpose: header for flower classifier backend.
- Important symbols: replace/destroy/stats/template create/destroy helpers and `prestera_flower_prio_get()`.
- Dependencies: `struct flow_cls_offload` via `<net/pkt_cls.h>` and forward-declared `struct prestera_flow_block`.
- Integration role: called from flow-block dispatcher and matchall priority coordination code.
- Risks: none in the header itself.
- Study notes: exposed API makes template cleanup explicit, which matters because flow-block destruction must release cached ruleset references.
