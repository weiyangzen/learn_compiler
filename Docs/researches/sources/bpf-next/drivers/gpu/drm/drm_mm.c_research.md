# Research: sources/bpf-next/drivers/gpu/drm/drm_mm.c

Source group: `group-001634-21f1fe5a6014`
Grouped report: `Docs/researches/groups/group-001634-21f1fe5a6014_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_mm.c`
Purpose: Simple DRM-core range allocator for GPU/display memory regions, with support for placement constraints, interval overlap queries, and eviction scanning.

Important symbols/configuration:
- Core structures are `drm_mm` and `drm_mm_node`; allocations are externally owned.
- Internal indexing:
- Interval tree over allocated nodes via `INTERVAL_TREE_DEFINE(...)`.
- Hole tracking by size (`holes_size`) and address (`holes_addr`) RB trees plus `hole_stack`.
- Allocation APIs: `drm_mm_reserve_node()`, `drm_mm_insert_node_in_range()`, `drm_mm_remove_node()`.
- Scan/eviction APIs: `drm_mm_scan_init_with_range()`, `drm_mm_scan_add_block()`, `drm_mm_scan_remove_block()`, `drm_mm_scan_color_evict()`.
- Init/debug: `drm_mm_init()`, `drm_mm_takedown()`, `drm_mm_print()`.
- `CONFIG_DRM_DEBUG_MM` adds per-node stack capture and leak reporting.

Dependencies:
- Linux RB trees, interval tree helpers, lists, seq/debug printing, slab allocation, and optional stack depot.
- DRM core printing/debug macros and `drm_mm.h` macros/helpers.
- Optional `mm->color_adjust` callback supplied by drivers for custom placement gaps/guard pages.

Integration role:
- Shared allocator substrate for DRM drivers needing contiguous GPU/VRAM/GTT ranges with alignment, range, and color constraints.
- Interval tree export (`__drm_mm_interval_first`) supports overlap searches beyond simple allocation.

Risks:
- Explicitly not thread-safe; callers must serialize all mutations and scan sessions.
- `drm_mm_scan_*` requires strict LIFO removal order matching add order; violating it corrupts allocator state.
- Arithmetic around `start + size`, alignment, and range cropping is carefully guarded, but callers using invalid sizes/ranges still get `-ENOSPC` rather than richer diagnostics.
- `DRM_MM_INSERT_EVICT` and hole-stack behavior bias recently freed holes; fragmentation behavior is policy-sensitive.
- `drm_mm_takedown()` only warns on leaks; allocator misuse can persist until teardown.

Study notes:
- Hole state lives on the node preceding the hole, including `head_node`; that “sentinel hole” trick avoids many special cases.
- Best/low/high/evict placement policies are implemented by selecting different hole-tree traversals, not separate allocators.
- `color_adjust` is central to understanding nontrivial placements and scan-side “extra eviction” via `drm_mm_scan_color_evict()`.
