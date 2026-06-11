# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/pool.h

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/pool.h`
- Purpose: small public header for XSK pool access/setup helpers.
- Important symbols: `mlx5e_xsk_get_pool()` safely returns the per-channel `xsk_buff_pool *`; prototypes for `mlx5e_build_xsk_param()` and `mlx5e_xsk_setup_pool()`.
- Dependencies: `struct mlx5e_params`, `struct mlx5e_xsk`, and netdevice/XSK types from `en.h`.
- Integration role: shared interface between AF_XDP setup code and queue/channel code that needs to inspect bound pools.
- Risks/study notes: `mlx5e_xsk_get_pool()` returns `NULL` for missing `xsk`, missing pool array, or out-of-range queue index; callers must treat `NULL` as “not configured,” not just error.
