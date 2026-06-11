# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/dm.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/dm.c`
- Purpose: software-managed device-memory allocator for SW ICM object regions used by steering/header-modify/encap resources.
- Key symbols: `struct mlx5_dm` stores per-region allocation bitmaps under one spinlock; `mlx5_dm_create()` checks general-object SW_ICM support and allocates bitmaps sized from capability-reported log sizes; `mlx5_dm_sw_icm_alloc()` validates length/alignment, reserves a zero area in the proper bitmap, then creates a `SW_ICM` general object and returns physical address + object ID; `mlx5_dm_sw_icm_dealloc()` destroys the object then clears the bitmap range.
- Dependencies/integration/risks: depends on `MLX5_CAP_DEV_MEM` address/size capability fields and `CREATE/DESTROY_GENERAL_OBJECT`. Size constraints are strict: `length` must be a power of two and block-aligned; failure after bitmap reservation must correctly unwind.
