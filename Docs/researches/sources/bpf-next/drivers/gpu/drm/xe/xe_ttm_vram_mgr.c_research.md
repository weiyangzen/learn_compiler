# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_vram_mgr.c

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_vram_mgr.c`
- Purpose: main TTM VRAM allocator built on `gpu_buddy`, including allocation/free, placement compatibility checks, debug dumping, and DMA SG export for CPU-visible VRAM.
- Important symbols: `xe_ttm_vram_mgr_new()/del()`, `xe_ttm_vram_mgr_intersects()/compatible()`, `__xe_ttm_vram_mgr_init()`, `xe_ttm_vram_mgr_init()`, `xe_ttm_vram_mgr_alloc_sgt()/free_sgt()`, and visibility accounting helpers (`get_used`, `get_avail`, `get_cpu_visible_size`).
- Dependencies/integration: combines TTM resource management with `gpu_buddy` block allocation and Xe-specific visible-VRAM tracking. Exports scatter-gather tables through `dma_map_resource()` only when the resource is fully CPU-visible.
- Risks/study notes: visible-memory accounting is central and lock-protected; incorrect `used_visible_size` handling would break small-BAR behavior. Non-contiguous placements can still be marked contiguous after allocation if blocks ended up adjacent. SG export caps chunk size at 2 GiB because of SG table limits.
