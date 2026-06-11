# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_buddy.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_buddy.c`
- Purpose: generic buddy allocator used by SWS ICM pools.
- Important symbols: `mlx5dr_buddy_init()` creates one bitmap per order; `mlx5dr_buddy_alloc_mem()` finds/splits blocks; `mlx5dr_buddy_free_mem()` merges with free buddies.
- Dependencies: bitmap helpers, list membership for embedding into higher-level ICM pool structures.
- Integration role: low-level allocator for STE/action/pattern device-memory chunks.
- Risks: correctness depends entirely on consistent order/segment conversions (`seg <<= order` on alloc, `seg >>= order` on free); no internal locking, so callers must serialize.
- Study notes: `num_free[order]` is the fast availability summary; bitmaps store free blocks, not allocations.
