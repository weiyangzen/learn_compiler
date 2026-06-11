# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/srq.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/srq.h`
- Purpose: local SRQ API surface for rdmavt.
- Important symbols: prototypes for SRQ verbs handlers and `rvt_driver_srq_init()`.
- Dependencies: includes `<rdma/rdma_vt.h>`.
- Integration role: imported by `vt.h` so SRQ operations can be installed into the common device ops.
- Risks: none beyond keeping prototypes aligned with `srq.c`.
- Study notes: header is only an index; the queue semantics live in `srq.c` and shared queue structs.
