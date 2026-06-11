# Research: sources/bpf-next/kernel/time/timekeeping.c

Source group: `group-003940-4df7f1fc366c`
Grouped report: `Docs/researches/groups/group-003940-4df7f1fc366c_research.md`

## `sources/bpf-next/kernel/time/timekeeping.c`
- Purpose: core kernel timekeeping engine. It owns realtime/monotonic/raw state, fast read paths, clocksource switching, NTP adjustment, suspend/resume accounting, crosstimestamping, multigrain timestamp floor handling, and optional auxiliary clocks.
- Important symbols: `tk_core` (`timekeeper_data[TIMEKEEPER_CORE]`), `struct tk_fast` fast/NMI-safe readers, `timekeeping_update_from_shadow()` shadow-to-live commit path, `timekeeping_forward_now()`, `__timekeeping_advance()`, `do_settimeofday64()`, `do_adjtimex()`, `ktime_get_*()` accessors, `get_device_system_crosststamp()`, `timekeeping_suspend()/resume()`.
- Configuration/feature gates: `CONFIG_ARCH_WANTS_CLOCKSOURCE_READ_INLINE`, `CONFIG_PM_SLEEP`, `CONFIG_RTC_HCTOSYS_DEVICE`, `CONFIG_NTP_PPS`, `CONFIG_POSIX_AUX_CLOCKS`, `CONFIG_GENERIC_CLOCKEVENTS_COUPLED`. Many read paths also special-case `CONFIG_64BIT`.
- Dependencies: clocksource/clockevents APIs, NTP internals (`ntp_*`, `second_overflow()`), VDSO update hooks, pvclock notifier chain, timerfd/hrtimer notification helpers, security/time-setting entry points from `time.c`, and debug hooks from `timekeeping_internal.h`.
- Integration role: this is the backend for syscall code in `time.c`, fast timestamp readers throughout the kernel, suspend/resume, and optional userspace-exposed auxiliary clocks via sysfs and `clock_aux`.
- Concurrency model: state is duplicated between live and shadow `struct timekeeper`; updates occur under `tk_core.lock` then publish via seqcount. Fast readers use a latch-based double buffer (`tk_fast_mono/raw`) for NMI-safe access with documented monotonicity caveats during updates.
- Risks: heavy dependence on lock/seqcount pairing and careful offset math; fast readers can observe temporary ordering anomalies; suspend/resume has multiple clock-source fallback paths; crosstimestamp conversion can fail on clocksource changes or overflow; auxiliary clocks add parallel timekeeper state that must track core clocksource changes.
- Study notes: good anchor functions are `tk_setup_internals()`, `timekeeping_update_from_shadow()`, `__timekeeping_advance()`, and `__do_adjtimex()`. The multigrain floor (`mg_floor`) is filesystem-oriented and intentionally not a general timestamp API.
