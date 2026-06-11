# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_vma.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma.c`
- Purpose: core implementation of i915 VMA lifecycle for GEM objects bound into an address space: creation/lookup, page-view materialization, GTT insertion, bind/unbind, pin/unpin, iomap, active tracking, and deferred destruction.
- Important symbols: `i915_vma_instance()` enforces singleton-per-`(obj, vm, view)` via rb-tree lookup plus `vma_create()`; `i915_vma_pin_ww()` is the main slow path that gets pages, allocates address space, binds PTEs, and pins; `i915_vma_bind()` and `__i915_vma_evict()` are the bind/unbind pivots; `i915_vma_get_pages()` / `i915_vma_put_pages()` manage view-specific SG tables; `i915_vma_close()` / `i915_vma_parked()` implement delayed teardown for closed per-ppGTT VMAs.
- Dependencies/configuration: tightly coupled to GEM object page pinning, DRM MM, dma-fence / `i915_active`, GT runtime PM, fence regs, GGTT/PPGTT backends through `vma->ops`, and optional debug/selftest paths under `CONFIG_DRM_I915_DEBUG_GEM`, `CONFIG_DRM_I915_ERRLOG_GEM`, `CONFIG_DRM_I915_SELFTEST`.
- Integration role: sits between GEM objects and VM backends. It translates object backing into bindable resources, tracks CPU/GPU access ordering, and coordinates async bind/unbind with `i915_vma_resource`.
- Risks: lock ordering and refcounting are delicate (`obj->vma.lock`, `vm->mutex`, reservation locks, runtime PM); async bind/unbind mixes worker fences with page lifetime accounting; view-specific SG generation for rotated/remapped/partial mappings is easy to get wrong; error recovery must clear `resource`, nodes, and page refs consistently.
- Study notes: trace the hot path `i915_vma_pin()` -> `i915_vma_pin_ww()` -> `i915_vma_insert()` -> `i915_vma_bind()` and the teardown `i915_vma_unbind()` -> `__i915_vma_unbind()` -> `__i915_vma_evict()`. Pay attention to `pages_count` encoding and the distinction between pin count, bind flags, and active fences.
