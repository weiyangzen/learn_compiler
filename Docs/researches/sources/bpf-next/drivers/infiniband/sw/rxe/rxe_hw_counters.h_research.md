# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_hw_counters.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_hw_counters.h`
- Purpose: RXE counter enum and stats function declarations.
- Important symbols: `enum rxe_counters` defines the exported counter ordering; `RXE_NUM_OF_COUNTERS` is used in a `BUILD_BUG_ON`.
- Dependencies: paired directly with `rxe_hw_counters.c`.
- Integration role: shared contract between counter producers and the RDMA stats export path.
- Risks: enum order must stay synchronized with `rxe_counter_descs[]`.
- Study notes: treat as the canonical counter index list.
