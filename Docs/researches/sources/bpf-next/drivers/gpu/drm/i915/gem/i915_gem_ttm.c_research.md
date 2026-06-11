# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm.c`
Main TTM-backed GEM backend for modern memory-region management, especially LMEM. It defines the TTM `ttm_tt` subclass (`struct i915_ttm_tt`), placement synthesis, TT populate/unpopulate for shmem-backed external pages, TTM device callbacks, GEM page acquisition via TTM validation/population, shrink/purge/truncate hooks, mmap fault handling, delayed destruction, and object initialization in `__i915_gem_ttm_object_init()`. Dependencies are deep: TTM core, buddy-region managers, shmem SG helpers, runtime PM, reservation objects, region lists, and i915 move/PM helpers; integration role is the bridge between GEM semantics and TTM placement/eviction/mmap machinery. Main risks are multi-state objects (`bo->resource` may be NULL, swapped, or iomem), split ownership between TTM LRU and i915 shrinker state, and many subtle cache/domain transitions after moves.
