# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_migrate.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_migrate.c`
- Purpose: tests and benchmarks the migrate/blitter-style copy and clear paths used for memory movement between internal memory and LMEM, including CCS handling and multithreaded stress.
- Important symbols/configuration: `sizes[]` covers page, chunk, and large-object sizes. `copy()` and `clear()` are generic harnesses around `intel_migrate_copy/clear` and `intel_context_migrate_copy/clear`. `intel_context_copy_ccs()` and `intel_migrate_ccs_copy()` specifically exercise flat-CCS metadata movement. `live_emit_pte_full_ring()` targets a reserved-space regression in `emit_pte()`. `threaded_migrate()` fans out stress via kthreads.
- Dependencies: GEM object creation in LMEM or internal memory, ww locking, migrate context creation/pinning, scatterlists, request waits, spinner-based ring pressure, PAT indices, CCS size macros, and `igt_flush_test`.
- Integration role: validates both per-migrate-context and “global” migrate helpers, correctness of copied/cleared contents, metadata clearing for flat CCS objects, and throughput via `intel_migrate_perf_selftests()`.
- Risks: correctness checks sample random offsets rather than full-byte compare, so corruption can be probabilistic. CCS tests depend on object region type and flat-CCS capability. The ring-space regression test deliberately pushes near-full-ring conditions around `emit_pte()`.
- Study notes: start with `copy()`/`clear()` for the common harness, then compare `__migrate_*` vs `__global_*`. The perf tests use median-style timing by sorting five samples and reporting weighted center values.
