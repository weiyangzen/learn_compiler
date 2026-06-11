# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/buddy.h

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/buddy.h`
- Purpose: declaration header for the buddy allocator.
- Important API: `mlx5hws_buddy_create()`, `mlx5hws_buddy_cleanup()`, `mlx5hws_buddy_alloc_mem()`, and `mlx5hws_buddy_free_mem()`.
- Data model: `mlx5hws_buddy_mem` exposes raw bitmap/free-count arrays plus `max_order`, so users of the type can inspect allocator state directly.
- Dependencies/integration: very small surface, intended to be embedded by higher-level pool code.
- Risks: no lifetime wrapper beyond create/cleanup, and no locking contract is encoded here.
- Study notes: pair this with `buddy.c`; there are no policy knobs here beyond `max_order`.
