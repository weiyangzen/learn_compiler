# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/umr.h

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/umr.h`
- Purpose: declarations and inline capability checks for mlx5 UMR (Unified Memory Region) operations used to register, revoke, and update memory-region translation/access state.
- Important symbols: `MLX5_MAX_UMR_SHIFT`, `MLX5_MAX_UMR_PAGES`, `MLX5_IB_UMR_XLT_ALIGNMENT`, `mlx5r_umr_get_xlt_octo()`, `mlx5r_umr_can_load_pas()`, `mlx5r_umr_can_reconfig()`, `struct mlx5r_umr_context`, `struct mlx5r_umr_wqe`.
- Dependencies: `mlx5_ib.h`, `MLX5_CAP_GEN()` capability bits, RDMA access flags such as `IB_ACCESS_REMOTE_ATOMIC` and `IB_ACCESS_RELAXED_ORDERING`.
- Integration role: gates higher-level WR construction in `wr.c`; exported prototypes cover MR revoke/reregistration, PAS/XLT updates, page-shift changes, and dma-buf page-size updates.
- Risks: capability predicates encode hardware quirks rather than simple feature presence; `length` cutoff depends on `PAGE_SIZE`; old hardware cannot update some MKC fields safely through UMR.
- Study notes: `mlx5r_umr_can_load_pas()` explicitly disables PAS-list use when `umr_modify_entity_size_disabled` is set because mkey-mask validation would always reject translation enablement.
