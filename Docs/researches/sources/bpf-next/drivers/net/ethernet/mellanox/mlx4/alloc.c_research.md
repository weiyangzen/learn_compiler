# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/alloc.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/alloc.c`
- Purpose: foundational resource management for mlx4: bitmap allocators, zone allocators, DMA/coherent queue buffers, doorbell pages, and generic HW queue resource bundles.
- Important symbols/configuration: `mlx4_bitmap_*`, zone allocator APIs (`mlx4_zone_allocator_create`, `mlx4_zone_add_one`, `mlx4_zone_alloc_entries`, `mlx4_zone_free_entries_unique`), buffer helpers (`mlx4_buf_alloc/free`), doorbell allocators (`mlx4_db_alloc/free`), and `mlx4_alloc_hwq_res/free_hwq_res`.
- Dependencies/integration: used by higher-level objects such as CQs and likely QPs/EQs; depends on `mlx4.h`, Linux bitmap/list/locking APIs, and DMA-coherent allocation.
- Risks/study notes: many APIs use `u32` plus `(u32)-1` as a sentinel, so callers must compare correctly; zone-allocation policy is priority/flag driven and subtle; direct-buffer allocation adjusts `page_shift` based on DMA alignment, which is easy to misread during debugging.
