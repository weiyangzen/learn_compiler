# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_verbs.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_verbs.c`
- Purpose: RDMA verbs provider implementation for RXE device, port, AH, SRQ, QP, CQ, and MR operations, plus `ib_device_ops` registration.
- Important symbols: Query/modify entry points (`rxe_query_device`, `rxe_query_port`, `rxe_modify_qp`, etc.); resource create/destroy paths that allocate from pools and initialize subordinate queues/tasks; post paths (`rxe_post_send`, `rxe_post_recv`, `rxe_post_srq_recv`); MR registration including ODP path in `rxe_reg_user_mr()`; `rxe_dev_ops` and `rxe_register_device()`.
- Dependencies/config: Ties together essentially every RXE subsystem: pools, queues, QPs, SRQs, CQs, MR code, netdev binding, and user mmap/UAPI helpers. Uses core RDMA registration APIs.
- Integration role: This is the driver-facing API surface exposed to kernel and userspace RDMA consumers.
- Risks/study notes: Many paths rely on two-step pool publication (`rxe_add_to_pool()` then `rxe_finalize()`). User/kernel posting paths differ: kernel send posting validates and enqueues immediately; userspace relies on scheduled protocol processing. Feature exposure in `rxe_dev_ops` must match implemented behaviors.
