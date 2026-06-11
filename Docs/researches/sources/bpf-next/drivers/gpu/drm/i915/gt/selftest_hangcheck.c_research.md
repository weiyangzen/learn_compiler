# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_hangcheck.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_hangcheck.c`
- Purpose: large live-selftest suite for GT hang detection, engine reset, reset accounting, queue replay, eviction during hangs, and atomic-context reset paths.
- Important symbols/configuration: `struct hang` packages a kernel context plus HWS/batch objects; `hang_init()`, `hang_create_request()`, `wait_until_running()`, and `hang_fini()` build a deliberately self-looping batch that writes its seqno then spins. `TEST_ACTIVE/TEST_OTHERS/TEST_SELF/TEST_PRIORITY` drive reset-matrix scenarios. `fake_hangcheck()` forces reset paths through `intel_gt_reset()`.
- Dependencies: heavily tied to i915 request/VMA/context internals, scheduler selftest helpers, heartbeat control, reset counters, GT wedge handling, `igt_spinner`, `igt_flush_test`, kthreads/workers, and atomic-section helpers.
- Integration role: this is the main validation layer for hangcheck/reset behavior across per-engine reset, full GT reset, GuC vs non-GuC behavior, request error propagation, pending queue survival, eviction waiters, and error-handler entrypoints. `intel_hangcheck_live_selftests()` registers the subtests behind `intel_has_gpu_reset()`.
- Risks: many tests intentionally manipulate reset flags, disable heartbeat, park requests in hung states, or inject reset timeouts; failures can wedge the GT, expose scheduler accounting bugs, or reveal subtle differences between GuC and KMD reset paths. Several paths depend on exact fence/error semantics (`-EIO`, seqno writes, callback waiters).
- Study notes: start with `hang_create_request()` because it shows the exact MI command stream used to fabricate hangs across GPU generations; then trace `__igt_reset_engine()`, `__igt_reset_engines()`, and `__igt_reset_evict_vma()` for the core reset scenarios.
