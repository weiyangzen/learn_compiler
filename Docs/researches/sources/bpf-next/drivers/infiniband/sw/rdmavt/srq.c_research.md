# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/srq.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/srq.c`
- Purpose: shared receive queue creation, resize/modify, query, and destruction for rdmavt.
- Important symbols: `rvt_create_srq()`, `rvt_modify_srq()`, `rvt_query_srq()`, `rvt_destroy_srq()`, plus `rvt_driver_srq_init()` for per-device counters.
- Dependencies: reuses `rvt_alloc_rq()` from `qp.c`, mmap helpers for userspace queue exposure, and device accounting in `rvt_dev_info`.
- Integration role: provides SRQ verbs backing for `vt.c`; QP receive paths in `qp.c` consume SRQ queues via the same `rvt_rq`/`rvt_rwqe` layout.
- Risks: resize path copies live queue contents while validating user-visible head/tail pointers; user-mapped SRQs depend on offset handoff through `ib_udata`.
- Study notes: compare the SRQ resize/copy path with the simpler non-shared QP RQ setup in `rvt_create_qp()`.
