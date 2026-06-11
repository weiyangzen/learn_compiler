# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/srq.c

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/srq.c`
Purpose: mlx4 shared receive queue implementation covering SRQ creation, arming/query, destruction, and posting receive WRs.

- Important symbols: `mlx4_ib_create_srq()`, `mlx4_ib_modify_srq()`, `mlx4_ib_query_srq()`, `mlx4_ib_destroy_srq()`, `mlx4_ib_post_srq_recv()`, `mlx4_ib_free_srq_wqe()`, `mlx4_ib_srq_event()`.
- Configuration/details: only `IB_SRQT_BASIC` and `IB_SRQT_XRC` are accepted; SRQ ring size is rounded to power-of-two and one extra slot is reserved; descriptor size is `max(32, roundup_pow_of_two(next_seg + sges))`.
- Dependencies: mlx4 SRQ core (`mlx4_srq_alloc/free/query/arm`), doorbell and MTT helpers, optional userspace memory registration via `ib_umem_get`, RDMA event delivery.
- Integration role: provides receive-buffer sharing for multiple QPs/XRC endpoints and exports an RDMA-core-facing SRQ object backed by mlx4 ring descriptors.
- Risks: kernel and user paths diverge significantly; posting path depends on head/tail free-list discipline and does not resize; internal error state short-circuits posting; cleanup must match whether `umem` or kernel buffer was used.
- Study notes: the kernel path initializes a linked free-list inside WQEs using `next_wqe_index`; post path consumes that free-list and advances `wqe_ctr` for the hardware doorbell.
