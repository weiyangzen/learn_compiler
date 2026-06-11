# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/qp.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/qp.h`
- Purpose: public local declarations for rdmavt QP and receive-queue helpers.
- Important symbols: prototypes for QP verbs entry points, WSS init/exit, and shared receive-queue allocator `rvt_alloc_rq()`.
- Dependencies: includes `<rdma/rdmavt_qp.h>`, so most data structures live in shared RDMA headers rather than here.
- Integration role: consumed by `vt.h`, `srq.c`, and other rdmavt modules to call QP-layer services.
- Risks: thin header; correctness depends on matching external struct definitions and the implementation in `qp.c`.
- Study notes: use this as the index for which QP operations rdmavt exports upward into device registration.
