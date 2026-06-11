# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_matchall.h

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_matchall.h`
- Purpose: header for matchall backend.
- Important symbols: replace/destroy helpers and priority query.
- Dependencies: `struct tc_cls_matchall_offload` via `<net/pkt_cls.h>` and forward-declared flow block type.
- Integration role: used by flow dispatch and flower priority arbitration.
- Risks: none in the header itself.
- Study notes: API surface shows this backend is stateful enough to need explicit destroy and priority tracking, not just stateless action translation.
