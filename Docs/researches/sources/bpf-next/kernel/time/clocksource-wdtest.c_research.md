# Research: sources/bpf-next/kernel/time/clocksource-wdtest.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/clocksource-wdtest.c`
- Purpose: in-kernel watchdog unit test module for clocksource validation logic.
- Important symbols/config:
  - Synthetic `clocksource_wdtest_ktime` with `read = wdtest_ktime_read`, `CLOCK_SOURCE_MUST_VERIFY`, `CLOCK_SOURCE_WDTEST`, and optional `CLOCK_SOURCE_WDTEST_PERCPU`.
  - Test modes in `enum wdtest_states`: no fault, injected read delay, positive skew, negative skew, and per-CPU-only skew.
  - Lifecycle: `module_init(clocksource_wdtest_init)`, background `kthread_run(wdtest_func, ...)`, `module_exit(clocksource_wdtest_cleanup)`.
- Dependencies/integration:
  - Depends on clocksource watchdog internals in `clocksource.c`: it watches for `CLOCK_SOURCE_UNSTABLE` and `CLOCK_SOURCE_VALID_FOR_HRES`.
  - Uses `ktime_get_raw_fast_ns()` as the synthetic time base and `udelay()` to trigger watchdog readout timeout behavior.
- Risks/study notes:
  - Test logic is polling-based and keyed off `wdtest_test_count`, incremented once per watchdog interval.
  - The module unregisters/re-registers the synthetic clocksource between scenarios to reset watchdog state cleanly.
  - `CONFIG_TEST_CLOCKSOURCE_WATCHDOG` affects whether the worker thread exits after tests or idles until module unload.
