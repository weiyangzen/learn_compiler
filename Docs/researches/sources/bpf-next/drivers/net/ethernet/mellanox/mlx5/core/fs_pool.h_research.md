# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_pool.h

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_pool.h`
- Purpose: type definitions and prototypes for the generic bulk pool framework.
- Important symbols: `struct mlx5_fs_bulk`, `struct mlx5_fs_pool_index`, `struct mlx5_fs_pool_ops`, `struct mlx5_fs_pool`.
- Dependencies: `linux/mlx5/driver.h` for device type and kernel list/mutex infrastructure through included headers.
- Integration role: defines the callback contract resource-specific users must implement and the state layout shared with `fs_pool.c`.
- Risks: pool users manipulate `struct mlx5_fs_pool_index` values that are only valid for the lifetime of the referenced bulk; stale indices would be unsafe.
- Study notes: the API is deliberately low-level; callers should wrap it with resource-specific helpers instead of exposing raw pool indices widely.
