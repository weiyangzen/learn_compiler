# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_object.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_object.c`
Purpose: basic object-creation smoke tests plus a live test for huge fake GEM objects whose logical size exceeds physical backing.
Key symbols: `igt_gem_object()` checks shmem object creation; `igt_gem_huge()` uses `huge_gem_object()` and verifies page lookup wraps modulo the real page count.
Dependencies/integration: depends on mock device creation and the huge-object helper implementation exposed elsewhere.
Risks/study notes: intentionally minimal; `igt_gem_huge()` is mainly validating the helper’s page-index remapping contract rather than generic GEM behavior.
