# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_ft_pool.h

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_ft_pool.h`
- Purpose: public internal declarations for the flow-table size pool.
- Important symbols: `mlx5_ft_pool_init/destroy/get_avail_sz/put_sz`.
- Dependencies: `linux/mlx5/driver.h` and `fs_core.h` for `enum fs_flow_table_type`.
- Integration role: gives other FS code a minimal interface to reserve/release FT size classes without exposing the implementation struct.
- Risks: no ownership annotations in the interface; correctness depends on balanced `get_avail_sz()` and `put_sz()` usage.
- Study notes: read together with `fs_ft_pool.c`; the header is intentionally thin.
