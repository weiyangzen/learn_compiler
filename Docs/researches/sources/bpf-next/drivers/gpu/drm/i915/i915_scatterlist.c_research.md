# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_scatterlist.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scatterlist.c`
- Purpose: scatter-gather utilities for trimming tables and synthesizing refcounted `sg_table`s from DRM MM nodes or buddy allocations.
- Important symbols/config: `i915_sg_trim()`, `i915_refct_sgt_init()`, `i915_rsgt_from_mm_node()`, `i915_rsgt_from_buddy_resource()`, private release callback `i915_refct_sgt_release()`.
- Dependencies/integration: depends on Linux SG APIs, DRM MM nodes, GPU buddy blocks, and the i915 TTM buddy resource wrapper. These helpers bridge allocator metadata into DMA/GTT mapping-friendly SG tables.
- Risks: segment construction must respect `UINT_MAX`/DMA segment limits and `page_alignment`; miscalculation would produce invalid DMA lengths or overflow entry counts. Both constructors rely on contiguous-range coalescing and then trim unused preallocated entries.
- Study notes: the two constructors are structurally parallel; compare them to understand how i915 abstracts over DRM MM versus buddy allocator backing.
