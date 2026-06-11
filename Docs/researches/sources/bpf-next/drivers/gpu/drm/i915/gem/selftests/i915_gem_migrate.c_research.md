# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_migrate.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_migrate.c`
Purpose: live tests for memory-region migration between LMEM and SMEM, including create-time placement, explicit migration correctness, fallback/error-path behavior, and async unbind during migration.
Key symbols: `igt_create_migrate()` validates content across `i915_gem_object_migrate()`; `lmem_pages_migrate_one()` toggles backing region; `__igt_lmem_pages_migrate()` performs repeated migrate/wait/check cycles; `igt_lmem_pages_failsafe_migrate()` and `igt_lmem_async_migrate()` inject simulated GPU/allocation failures.
Dependencies/integration: uses TTM migration hooks, `intel_migrate_clear`, request fences in object reservations, spinner-based dependency chains, PPGTT binding, and GT reset/wedge handling.
Risks/study notes: failure-mode tests intentionally wedge GTs and then verify/reset them; `ban_memcpy` distinguishes hard failure from CPU-copy fallback; async migration correctness is inferred from not blocking behind a non-preemptible spinner plus final content checks.
