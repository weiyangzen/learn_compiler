# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/selftest_guc_hangcheck.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/selftest_guc_hangcheck.c`
- Purpose: verifies that a GuC reset while a spinner is active causes the heartbeat/reset path to recover and accept later work.
- Important symbols/config: `intel_hang_guc()` drives the scenario; `BEAT_INTERVAL` shortens heartbeat to 100 ms; `nop_request()` submits a post-recovery smoke test.
- Dependencies/integration: uses `igt_spinner`, engine heartbeat control, `intel_reset_guc()`, `GUC_STATUS`/`GS_MIA_IN_RESET`, reset counters, and live subtest wrapper `intel_guc_hang_check()`.
- Risks/study notes: depends on reset-capable hardware and accurate reset-count observation; the test mutates engine heartbeat interval and must restore it; failure paths try to preserve cleanup but still rely on runtime PM and spinner teardown order.
