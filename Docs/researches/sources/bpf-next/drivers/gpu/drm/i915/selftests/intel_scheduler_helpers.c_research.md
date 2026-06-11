# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_scheduler_helpers.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_scheduler_helpers.c`
Purpose: helper utilities for scheduler/reset-oriented selftests.

Important symbols/configuration: `intel_selftest_find_any_engine()` returns the first engine; `intel_selftest_modify_policy()` snapshots engine policy then applies either fast-reset mode or no-hangcheck mode, optionally pushing updates through GuC global policies; `intel_selftest_restore_policy()` reverts saved state; `intel_selftest_wait_for_rq()` waits up to 10s for request completion/reset.

Dependencies/integration: touches engine flags, engine properties (`timeslice_duration_ms`, `preempt_timeout_ms`), `i915->params.reset`, GuC policy update, and request wait APIs.

Risks: mutates global/engine scheduling policy in place; callers must restore state or later tests may run under altered scheduling/reset parameters.

Study notes: this file documents the test-time scheduler knobs the i915 selftest code considers safe to override, especially for accelerating reset/preemption scenarios.
