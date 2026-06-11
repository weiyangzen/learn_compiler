# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_phys.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_phys.c`
Purpose: mock test of the legacy “phys object” path that converts a shmem object into contiguous physical backing.
Key symbols: `mock_phys_object()` checks `i915_gem_object_attach_phys()`, loss of `struct page` backing, pages being pinned, and dirtying via GTT domain transition.
Dependencies/integration: relies on shmem GEM object creation and the phys attach API on a mock device.
Risks/study notes: narrow coverage but useful because phys objects have unusual ownership/copyback semantics; the post-attach `set_to_gtt_domain()` is there to force a dirty/copyback-relevant state.
