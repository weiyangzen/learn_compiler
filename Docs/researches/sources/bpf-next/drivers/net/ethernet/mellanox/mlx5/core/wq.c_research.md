# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/wq.c

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/wq.c`
Purpose: alloc/free and reset helpers for mlx5 work-queue backing storage: cyclic WQs, combined QP WQs, CQ WQs, and linked-list WQs. Important symbols: `mlx5_wq_cyc_create()`, `mlx5_wq_qp_create()`, `mlx5_cqwq_create()`, `mlx5_wq_ll_create()`, `mlx5_wq_destroy()`, plus `mlx5_wq_ll_init_list()`. Dependencies/integration: uses doorbell allocator and fragmented buffer allocator, consumes log-size/stride fields from firmware context blobs, and feeds higher mlx5 queue objects. Risks/study notes: queue layout math is low-level and page-sensitive, especially the QP path where SQ may share the same page region as RQ; failures must unwind DB and frag-buf ownership correctly.
