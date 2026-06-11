# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_gem_evict.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_gem_evict.c`
- Purpose: mock/live selftests for GGTT/VM eviction behavior, overcommit handling, cache-color-aware eviction, and request-context eviction pressure.
- Important symbols: `populate_ggtt()`, `igt_evict_something()`, `igt_overcommit()`, `igt_evict_for_vma()`, `igt_evict_for_cache_color()`, `igt_evict_vm()`, `igt_evict_contexts()`, and selftest entrypoints.
- Dependencies/integration: uses internal GEM object creation, GGTT pinning, eviction APIs, mock device support, runtime PM for live context test, and request/context creation on engines.
- Risks/study notes: “tiling quirk” is repurposed as ownership tagging in tests. `igt_evict_contexts()` fabricates a constrained GGTT by inserting unevictable nodes and checks that context GGTT allocations trigger eviction, which matters mainly on full-PPGTT systems.
