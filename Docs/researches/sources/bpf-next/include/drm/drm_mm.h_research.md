# Research: sources/bpf-next/include/drm/drm_mm.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_mm.h`
- Purpose: DRM’s generic range allocator for GPU-visible address spaces and memory regions, with allocation, reservation, interval lookup, and eviction scanning support.
- Important symbols: `struct drm_mm_node`, `struct drm_mm`, `struct drm_mm_scan`, `enum drm_mm_insert_mode`, and APIs such as `drm_mm_init/takedown`, `drm_mm_insert_node_in_range`, `drm_mm_remove_node`, `drm_mm_reserve_node`, scan helpers, and iterator macros.
- Data structure design: nodes live in ordered lists plus RB trees for intervals and hole search (`holes_size`, `holes_addr`), with per-node hole metadata. Optional `color_adjust()` lets drivers further constrain placements, e.g. guard pages or bank/coloring rules.
- Dependencies/configuration: depends on Linux lists/RB trees/spinlocks; `CONFIG_DRM_DEBUG_MM` upgrades `DRM_MM_BUG_ON()` and records stack depot handles for debugging.
- Integration role: foundational allocator used by many DRM subsystems and drivers when carving GPU VA, GTT, or VRAM-like linear regions.
- Risks/study notes: iterator contracts are strict. `drm_mm_for_each_node_in_range()` can misbehave if the queried range exceeds allocator bounds, as documented. Scan mode temporarily restricts allowed operations to add/remove from the scan list only, so eviction workflows must be carefully serialized.
