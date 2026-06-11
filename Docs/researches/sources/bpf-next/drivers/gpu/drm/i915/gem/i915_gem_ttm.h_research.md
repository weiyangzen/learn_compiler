# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm.h

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm.h`
Declares GEM↔TTM conversion helpers, TTM placement constants (`I915_PL_*`), object init, cached SG helpers, purge/LRU APIs, and predicates for whether a TTM resource is GTT-bound as LMEM or CPU-mapped as iomem. Integration role is the shared contract among the TTM backend, move code, and PM backup logic. Study note: `i915_ttm_is_ghost_object()` is important because TTM callbacks may see non-i915 ghost BOs.
