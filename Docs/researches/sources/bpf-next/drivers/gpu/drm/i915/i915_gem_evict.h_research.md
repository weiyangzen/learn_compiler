# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gem_evict.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_evict.h`
Purpose and integration: prototypes for the three eviction entrypoints.

Important symbols/config: exports `i915_gem_evict_something()`, `i915_gem_evict_for_node()`, and `i915_gem_evict_vm()`.

Risks and study notes: the semantics are entirely in the `.c` file; the key study point is which caller uses full-search eviction versus fixed-range eviction.
