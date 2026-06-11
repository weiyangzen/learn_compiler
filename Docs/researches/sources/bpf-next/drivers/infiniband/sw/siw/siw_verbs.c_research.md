# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_verbs.c

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_verbs.c`
- Purpose: RDMA verbs surface for SIW: context/PD/QP/CQ/MR/SRQ creation and destruction, posting send/recv work, mmap of user queues/CQs, query/modify operations, and async event emission.
- Important symbols/configuration: `siw_device_ops` in `siw_main.c` points here for nearly all verbs. Key functions are `siw_create_qp`, `siw_post_send`, `siw_post_receive`, `siw_create_cq`, `siw_reg_user_mr`, `siw_alloc_mr`, `siw_get_dma_mr`, `siw_create_srq`, and event helpers `siw_qp_event`/`siw_cq_event`/`siw_srq_event`.
- Dependencies/integration: ties RDMA core objects to SIW internal structures, uses memory helpers, QP state logic, CQ reaping, and CM hooks. User-mode resources are exposed through `rdma_user_mmap_entry`.
- Risks: many paths distinguish kernel resources from user-mapped queues and reject unsupported combinations. Error unwinding must clean xarray entries, mmap entries, and object counters consistently. `siw_post_send()` mixes immediate validation errors with already-enqueued work.
- Study notes: this is the best file for user-visible semantics. It shows what SIW actually supports: RC QPs only, no resize support in SRQ, limited atomic capability, inline limits, single-SGE READ requests, etc.
