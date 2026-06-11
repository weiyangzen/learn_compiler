# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pool.c

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pool.c`
- Purpose: implements low-level STE/STC resource pools with either bitmap or buddy allocation and optional FDB mirror resource allocation.
- Important symbols/config: `hws_pool_create_one_resource()` issues FW STE/STC create commands; `hws_pool_buddy_*` and `hws_pool_bitmap_*` provide two allocator backends; `mlx5hws_pool_create()` chooses backend from `MLX5HWS_POOL_FLAG_BUDDY` and records allocation size, table type, and optimization mode.
- Dependencies/integration: depends on `buddy.h`, command-layer STE/STC create/destroy functions, and table-type mapping helpers. Higher layers use returned base IDs plus db-managed offsets to carve ranges for match/action resources.
- Risks/study notes: bitmap mode only supports order-0 allocations; destroy only logs if the pool is not fully returned; optimization flags can deliberately allocate zero-sized original or mirror ranges for one-sided FDB use.
