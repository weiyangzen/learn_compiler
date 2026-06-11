# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/buddy.c

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/buddy.c`
- Purpose: simple buddy allocator over bitmap arrays for variable-order segment allocation.
- Core logic: `mlx5hws_buddy_alloc_mem()` finds the smallest free segment at or above the requested order, clears it, recursively splits larger blocks, and returns a segment index shifted by order; `mlx5hws_buddy_free_mem()` merges with free buddies while possible.
- Important symbols: `mlx5hws_buddy_mem` stores one bitmap and free-count per order, with `max_order` defining total managed space.
- Dependencies/integration: uses kernel bitmap helpers, `kcalloc`, `bitmap_zalloc`, `find_first_bit`, and warning macros. It is likely consumed by generic pool code, not directly by steering logic in this prompt.
- Risks: return type for allocation is `int`, with negative errors and non-negative segment indices sharing the same channel; callers must distinguish correctly. No internal locking exists, so synchronization must be external.
- Study notes: this is infrastructure. Understanding its segment numbering (`seg <<= order` on alloc, `seg >>= order` on free) helps when reading pool chunk offsets elsewhere.
