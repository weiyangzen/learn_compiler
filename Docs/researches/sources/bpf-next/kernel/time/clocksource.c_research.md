# Research: sources/bpf-next/kernel/time/clocksource.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/clocksource.c`
- Purpose: central clocksource manager: registration, selection, fallback, watchdog validation, suspend-time source selection, sysfs control, and boot overrides.
- Important symbols/config:
  - Global state: `curr_clocksource`, `suspend_clocksource`, sorted `clocksource_list`, `clocksource_mutex`, `override_name`, `finished_booting`.
  - Exported/shared helpers: `clocks_calc_mult_shift()`, `__clocksource_update_freq_scale()`, `__clocksource_register_scale()`, `clocksource_unregister()`, `clocksource_mark_unstable()`, `clocksource_touch_watchdog()`.
  - `CONFIG_CLOCKSOURCE_WATCHDOG`: watchdog list/timer/workqueue/kthread, reference clocksource selection, frequency skew checks, remote CPU skew checks, re-rating unstable sources.
  - Sysfs ABI (`CONFIG_SYSFS`): current, available, and unbind interfaces.
  - Boot params: `clocksource=` and deprecated `clock=`.
- Dependencies/integration:
  - Integrates with timekeeping (`timekeeping_notify()`), tick mode (`tick_oneshot_mode_active()`, `tick_clock_notify()`), suspend/resume paths, CPU topology/NUMA for remote skew timeouts, and VDSO mode validation.
  - Registration path configures mult/shift, max adjustment, max idle time, watchdog role, suspend-role candidacy, and then performs selection.
- Risks/study notes:
  - Selection is rating-ordered but filtered by HRT capability during oneshot/nohz operation and by user override.
  - Watchdog logic distinguishes “clocksource being tested” vs “clocksource acting as watchdog” by `CLOCK_SOURCE_MUST_VERIFY`.
  - Remote skew checking is notably elaborate: cross-CPU handshake via `call_single_data_t`, sequence numbers, timeout scaling by NUMA distance, and raw cycle ordering checks.
  - Suspend timing is separate from active selection; a nonstop source may be chosen just to measure suspend duration.
