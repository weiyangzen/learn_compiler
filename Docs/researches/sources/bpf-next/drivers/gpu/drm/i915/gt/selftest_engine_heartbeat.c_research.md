# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_heartbeat.c

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_heartbeat.c`
Purpose: selftests and helpers around engine heartbeat, idle-barrier flushing, and heartbeat enable/disable behavior.

Important symbols/configuration:
- Heartbeat control helpers: `reset_heartbeat()`, `st_engine_heartbeat_disable[_no_pm]()`, `st_engine_heartbeat_enable[_no_pm]()`.
- Barrier/timeline sync: `timeline_sync()`, `engine_sync_barrier()`.
- `struct pulse` wraps an `i915_active` object to observe idle-barrier retirement.
- `__live_idle_pulse()` tests that either `intel_engine_flush_barriers()` or `intel_engine_pulse()` drains barrier tasks.
- `__live_heartbeat_off()` verifies disabling heartbeat cancels scheduled work and releases systole state.
- Exported suite: `intel_heartbeat_live_selftests()`.

Dependencies:
- Uses engine PM, delayed work, `i915_active`, timeline fences, engine dump/trace facilities, and selftest wrappers.

Integration role:
- Exercises the engine heartbeat subsystem as both a liveness mechanism and a barrier-flush path.

Risks:
- Timing- and workqueue-sensitive; false negatives are possible if scheduling stalls exceed expectations.
- Helpers intentionally manipulate `heartbeat_interval_ms`; callers must restore defaults to avoid cross-test contamination.

Study notes:
- `struct pulse` is a clear example of how `i915_active` is used to model deferred completion callbacks.
- The `_no_pm` variants are important when a test wants heartbeat parked without making the engine appear artificially busy.
