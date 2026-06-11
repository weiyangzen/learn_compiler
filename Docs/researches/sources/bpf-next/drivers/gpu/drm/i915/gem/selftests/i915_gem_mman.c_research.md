# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_mman.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_mman.c`
Purpose: broad mmap/GGTT-memory-management selftests for partial tiling views, mmap offset exhaustion, mmap read/write correctness across mapping types, page-fault-driven migration, access via `access_process_vm`, revoke semantics, and GPU execution from mmap’d memory.
Key symbols: tiling helpers `tiled_offset`, `check_partial_mapping(s)`; mmap helpers `__igt_mmap`, `__igt_mmap_access`, `__igt_mmap_gpu`, `__igt_mmap_revoke`; migration fault test `__igt_mmap_migrate()` with flags controlling topdown placement, fill pressure, evictability, unfaultable expectations, and simulated GPU failure.
Dependencies/integration: touches GGTT partial views, fencing/tiling setup, mmap offset manager internals, retire worker control, TTM-backed visible-memory sizing, migration fault handling, and current task `mm`.
Risks/study notes: this file mixes many subsystems and intentionally manipulates resource pressure; `IGT_MMAP_MIGRATE_FAIL_GPU` expects GT wedging and object unknown-state; partial-tiling checks rely on manual swizzle math and are sensitive to hardware quirks like bit17 swizzle and pin-swizzled-pages.
