# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_coherency.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_coherency.c`
Purpose: cross-domain coherency test for CPU, GGTT, WC, and GPU writes/reads against a single-page internal GEM object.
Key symbols: per-domain accessors `cpu_set/get`, `gtt_set/get`, `wc_set/get`, `gpu_set`; `igt_coherency_mode[]` enumerates allowed mode combinations with capability predicates.
Dependencies/integration: exercises `i915_gem_object_prepare_read/write`, domain transitions (`set_to_gtt_domain`, `set_to_wc_domain`), GGTT pin+iomap, WC mappings, and MI store-dword command emission on a randomly chosen engine.
Risks/study notes: test assumes cache-domain APIs fully serialize visibility; `gpu` is write-only in the matrix, so stale-write overwrite/read combinations are the key signal; failures narrow to domain-transition or flushing bugs rather than content-generation bugs because offsets/values are randomized but simple.
