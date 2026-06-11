# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_lmem.c

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_lmem.c`
- Purpose: local-memory helpers for LMEM-backed GEM objects, including I/O mapping, creation, and data upload helpers.
- Important symbols: `i915_gem_object_lmem_io_map()` maps contiguous LMEM pages through the region iomap; `i915_gem_object_is_lmem()` checks current/effective residency; `__i915_gem_object_create_lmem_with_ps()` and `i915_gem_object_create_lmem()` allocate from `INTEL_REGION_LMEM_0`; `i915_gem_object_create_lmem_from_data()` uploads initial bytes via pinned WC map and flush.
- Dependencies/configuration: depends on memory-region abstraction, region-based object creation, and `HAS_LMEM` callers elsewhere; assumes contiguous objects for direct iomap helper.
- Integration role: this is the GEM-side LMEM convenience layer used by display/GT paths that need explicit local-memory objects or residency checks.
- Risks/study notes: `i915_gem_object_is_lmem()` is only strongly meaningful under lock for migratable+evictable objects; page-size forcing can create objects unsuitable for GTT insertion if misused.
