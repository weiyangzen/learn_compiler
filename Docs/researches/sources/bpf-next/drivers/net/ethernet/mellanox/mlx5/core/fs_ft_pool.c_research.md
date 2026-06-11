# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_ft_pool.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_ft_pool.c`
- Purpose: tracks available firmware flow-table sizes from a software-maintained pool model because firmware does not report usage.
- Important symbols: static `FT_POOLS[]` defines supported table sizes plus a special size `1` for termination tables; `struct mlx5_ft_pool` stores remaining table counts per size bucket.
- Configuration: each size pool gets `16 MiB / pool_size` slots, derived from `FT_SIZE`. `mlx5_ft_pool_get_avail_sz()` filters by requested size and device capability `log_max_ft_size`.
- Dependencies: `MLX5_CAP_FLOWTABLE_TYPE` from `fs_core.h` and device-private storage `dev->priv.ft_pool`.
- Integration role: callers ask for an allocatable FT size compatible with a table type and desired size; the pool decrements internal availability and later restores it with `mlx5_ft_pool_put_sz()`.
- Risks: this is an approximation of firmware behavior, not firmware-backed accounting. Mismatched `put_sz()` calls or forgotten puts will skew availability permanently for the device lifetime. `MLX5_FS_MAX_POOL_SIZE` requests prefer the largest suitable remaining pool, which can increase fragmentation.
- Study notes: this is separate from `fs_pool.c`; this file manages size-class capacity, not generic bitmap-based unit allocation.
