# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_qp.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_qp.c`
Purpose: queue pair creation, destruction, state transitions, kernel WQE layout, and send/receive posting.

Important symbols: `pvrdma_create_qp()`, `pvrdma_destroy_qp()`, `pvrdma_modify_qp()`, `pvrdma_query_qp()`, `pvrdma_post_send()`, `pvrdma_post_recv()`, and helpers for CQ locking/flush/reset. Kernel QPs use page-directory-backed SQ/RQ rings; user QPs pin supplied buffers via `ib_umem`.

Dependencies/integration: consumes CQs, optional SRQs, MRs for fast-reg WQEs, ring helpers, page-dir helpers, and the device command API. QP handles are stored in `dev->qp_tbl` for completion and async-event lookup.

Risks/study notes: table indexing is again mixed between `% max_qp` and direct handle indexing on free, mirroring the CQ code. The posting path validates opcodes and SGE counts but otherwise trusts the device/backend to reject state/semantic errors beyond local checks. CQ lock ordering is deliberately handle-based to avoid deadlock during flush/reset.
