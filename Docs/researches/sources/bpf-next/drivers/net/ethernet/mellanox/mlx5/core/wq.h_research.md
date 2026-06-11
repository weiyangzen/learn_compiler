# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/wq.h

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/wq.h`
Purpose: queue data structures and inline primitives for mlx5 WQ/CQ handling. Important symbols: `struct mlx5_wq_cyc`, `mlx5_cqwq`, `mlx5_wq_ll`, `mlx5_wq_ctrl`; inline helpers for size/full/empty, counter-to-index conversion, DB record updates, CQE ownership checks, and CQE access for 64B vs 128B stride. Dependencies/integration: depends on mlx5 IFC/CQ/QP headers and `mlx5_frag_buf_*` APIs; shared by queue producers/consumers across mlx5 core. Risks/study notes: many users rely on these helpers for barrier-sensitive producer/consumer behavior, and `mlx5_cqwq_get_cqe()` / enhanced completion ownership logic is fundamental to avoiding stale CQ reads.
