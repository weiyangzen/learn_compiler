# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_perf.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_perf.c`
Purpose: live perf/observability selftests for OA/perf stream setup and NOA-related GPU behavior.

Important symbols/configuration: `alloc_empty_config()` injects a dummy OA metric into `metrics_idr`; `test_stream()` opens a perf stream using render engine and a format keyed on `GRAPHICS_VER`; `live_noa_delay()` measures CPU/GPU delay around `stream->noa_wait`; `live_noa_gpr()` checks that NOA delay programming does not clobber GPR state or misuse context scratch; exported entry is `i915_perf_live_selftests()`.

Dependencies/integration: depends on `i915_perf`, OA config refcounting, `intel_engine_lookup_user`, render request emission, status page reads/writes, and `i915_live_subtests()`.

Risks: render-engine-only assumptions, format selection is hardware-version-sensitive, and timing thresholds are heuristic (`3/4x` to `3/2x` expected). Failures may indicate perf programming bugs or general request execution instability.

Study notes: valuable for understanding how perf streams are bootstrapped without userspace and how NOA delay interacts with command submission/state save-restore.
