# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_shrinker.h

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_shrinker.h`
Exports shrinker APIs and the flag bitmask used to choose reclaim modes: `I915_SHRINK_UNBOUND`, `BOUND`, `ACTIVE`, `VMAPS`, and `WRITEBACK`. It is the contract used by PM, shmem allocation slow paths, and vmap/oom notifiers. Study note: the public API returns freed pages, but callers still need to understand that reclaim may not translate directly to immediately free RAM.
