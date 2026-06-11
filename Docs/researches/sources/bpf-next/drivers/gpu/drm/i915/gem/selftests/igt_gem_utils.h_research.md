# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/igt_gem_utils.h

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/igt_gem_utils.h`
Purpose: declarations for selftest GEM helpers and a small unlocked wrapper for moving a VMA to active.
Key symbols: prototypes for `igt_request_alloc`, `igt_emit_store_dw`, `igt_gpu_fill_dw`; inline `igt_vma_move_to_active_unlocked()` wraps VMA lock/unlock around `i915_vma_move_to_active`.
Dependencies/integration: thin interface consumed by multiple selftest files to avoid duplicating request/batch logic.
Risks/study notes: the inline wrapper documents the expected lock boundary for callers that do not already hold the VMA lock.
