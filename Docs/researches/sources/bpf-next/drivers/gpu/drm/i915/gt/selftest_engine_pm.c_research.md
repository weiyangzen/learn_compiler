# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_pm.c

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_pm.c`
Purpose: engine PM selftests covering timestamp consistency, busy-time accounting, and PM wakeref behavior.

Important symbols/configuration:
- Statistics helpers: `cmp_u64()`, `trifilter()`.
- Request emitters: `emit_wait()`, `emit_store()`, `emit_srm()`.
- `__measure_timestamps()` runs a GPU request that records `RING_TIMESTAMP` and `RING_CTX_TIMESTAMP` around a controlled wait window.
- `__live_engine_timestamps()` checks wallclock vs ring timestamp and ring vs context timestamp consistency.
- `live_engine_busy_stats()` uses `igt_spinner` plus `intel_engine_get_busy_time()` to validate idle/busy accounting.
- `live_engine_pm()` stress-tests `intel_engine_pm_get_if_awake()`/async put under atomic-phase simulation.
- Entry point: `live_engine_pm_selftests()`.

Dependencies:
- Uses engine regs/commands, GT clock conversion helpers, spinner infrastructure, GT PM, RPS/heartbeat helpers, and atomic-phase test hooks.

Integration role:
- Validates that engine-local clocks and PM state accounting behave as expected under both idle and active load.

Risks:
- GuC submission needs a special wait path (`__spin_until_busier()`), showing busy stats are not synchronously updated everywhere.
- Busy/idle percentage checks use tight tolerances; marginal timing noise can matter.
- `cmp_u64()` compares pointer addresses instead of dereferenced values in the visible code, which would make median sorting of `ktime_t` samples incorrect; that is a notable apparent bug/risk in this subset.

Study notes:
- The test code doubles as documentation for how context timestamps differ from ring timestamps on Gen11.
- `live_engine_pm()` is useful for understanding intended concurrency semantics of engine wakeref acquisition from atomic contexts.
