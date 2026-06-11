## `sources/bpf-next/kernel/time/time.c`
- Purpose: user/kernel boundary for legacy and current time syscalls plus common time conversion helpers. It implements `time`, `stime`, `gettimeofday`, `settimeofday`, `adjtimex` variants and many exported jiffies/timespec conversion utilities.
- Important symbols: global `struct timezone sys_tz`; `do_sys_settimeofday64()` centralizes timezone/time setting; `get_old_timex32()` and `put_old_timex32()` bridge old 32-bit ABI; many exported helpers like `mktime64()`, `ns_to_timespec64()`, `timespec64_to_jiffies()`, `nsecs_to_jiffies64()`, `get_timespec64()`, `put_itimerspec64()`.
- Configuration gates: `__ARCH_WANT_SYS_TIME`, `CONFIG_COMPAT_32BIT_TIME`, `__ARCH_WANT_SYS_TIME32`, `CONFIG_COMPAT`, `CONFIG_64BIT` decide which syscall shims exist. Many conversion routines are compiled conditionally based on `HZ`, `BITS_PER_LONG`, and divisibility relations.
- Dependencies: relies on `ktime_get_real_seconds()`, `ktime_get_real_ts64()`, `do_settimeofday64()`, `do_adjtimex()`, `security_settime64()`, compat mode checks like `in_compat_syscall()`, and constants/macros from generated `timeconst.h`.
- Integration role: this is the syscall-facing layer over `timekeeping.c`; other kernel code consumes the exported conversion helpers and userspace ABI marshaling helpers.
- Risks: repeated user-copy code is ABI-sensitive; `settimeofday`/compat paths depend on strict microsecond-to-nanosecond validation; old 32-bit conversions can truncate or reinterpret fields; several helpers intentionally saturate to `MAX_JIFFY_OFFSET`, so callers must not assume exact arithmetic.
- Study notes: the file mixes two concerns: syscall ABI plumbing and generic time math. The exported helper set is broad, so it is also part of kernel-internal timing ABI.

## `sources/bpf-next/kernel/time/time_test.c`
- Purpose: KUnit coverage for `time64_to_tm()` over a very large date range.
- Important symbols: local helpers `is_leap()`, `last_day_of_month()`, `advance_date()`; main test `time64_to_tm_test_date_range()`.
- Dependencies: uses `kunit/test.h`, `linux/time.h`, `time64_to_tm()`, and `div_s64()`.
- Integration role: validates the calendar conversion algorithm in `timeconv.c` without depending on RTC helpers; it checks year/month/day/yday for every day in a 160000-year interval centered on 1970-01-01.
- Risks: this is marked `KUNIT_CASE_SLOW`; coverage is strong for daily boundaries but does not exercise timezone offsets or sub-day edge cases in `time64_to_tm()`.
- Study notes: the test intentionally uses signed `long year`, including negative years, which is why it keeps a private leap-year implementation instead of using common RTC helpers.

## `sources/bpf-next/kernel/time/timeconv.c`
- Purpose: convert Unix `time64_t` seconds plus offset into broken-down `struct tm`.
- Important symbols: `time64_to_tm()` is the only exported function here. It computes day/time split, weekday, then Gregorian year/month/day via a March-based computational calendar.
- Dependencies: `div_s64_rem()`, `div64_u64_rem()`, `upper_32_bits()`, `lower_32_bits()`, `struct tm`, and export/module infrastructure.
- Integration role: shared calendar decomposition routine for kernel consumers; directly tested by `time_test.c`.
- Risks: correctness depends on nontrivial arithmetic constants and wrap-safe signed/unsigned transitions; maintenance risk is interpretability rather than volume. The algorithm also only fills calendar fields visible here, not timezone/DST fields.
- Study notes: comments document the mathematical source and the “year starts in March” transformation. The large bias constant `2305843009213814918ULL` is central to avoiding negative-date issues.

## `sources/bpf-next/kernel/time/timecounter.c`
- Purpose: generic cyclecounter-backed nanosecond accumulator.
- Important symbols: `timecounter_init()`, internal `timecounter_read_delta()`, `timecounter_read()`.
- Dependencies: `struct timecounter`, `struct cyclecounter`, callback `cc->read()`, and `cyclecounter_cyc2ns()`.
- Integration role: wraps low-level counters into monotonic nanosecond accumulation, including masked rollover handling as long as there is at most one wrap between reads.
- Risks: the first `timecounter_read()` after init has undefined delta semantics per comment; correctness depends on caller read frequency and accurate `cc->mask`/`cc->shift`.
- Study notes: `tc->mask` is derived as `(1ULL << cc->shift) - 1`, separate from `cc->mask`; that detail matters when studying conversion precision and fractional carry via `tc->frac`.

## `sources/bpf-next/kernel/time/timekeeping.c`
- Purpose: core kernel timekeeping engine. It owns realtime/monotonic/raw state, fast read paths, clocksource switching, NTP adjustment, suspend/resume accounting, crosstimestamping, multigrain timestamp floor handling, and optional auxiliary clocks.
- Important symbols: `tk_core` (`timekeeper_data[TIMEKEEPER_CORE]`), `struct tk_fast` fast/NMI-safe readers, `timekeeping_update_from_shadow()` shadow-to-live commit path, `timekeeping_forward_now()`, `__timekeeping_advance()`, `do_settimeofday64()`, `do_adjtimex()`, `ktime_get_*()` accessors, `get_device_system_crosststamp()`, `timekeeping_suspend()/resume()`.
- Configuration/feature gates: `CONFIG_ARCH_WANTS_CLOCKSOURCE_READ_INLINE`, `CONFIG_PM_SLEEP`, `CONFIG_RTC_HCTOSYS_DEVICE`, `CONFIG_NTP_PPS`, `CONFIG_POSIX_AUX_CLOCKS`, `CONFIG_GENERIC_CLOCKEVENTS_COUPLED`. Many read paths also special-case `CONFIG_64BIT`.
- Dependencies: clocksource/clockevents APIs, NTP internals (`ntp_*`, `second_overflow()`), VDSO update hooks, pvclock notifier chain, timerfd/hrtimer notification helpers, security/time-setting entry points from `time.c`, and debug hooks from `timekeeping_internal.h`.
- Integration role: this is the backend for syscall code in `time.c`, fast timestamp readers throughout the kernel, suspend/resume, and optional userspace-exposed auxiliary clocks via sysfs and `clock_aux`.
- Concurrency model: state is duplicated between live and shadow `struct timekeeper`; updates occur under `tk_core.lock` then publish via seqcount. Fast readers use a latch-based double buffer (`tk_fast_mono/raw`) for NMI-safe access with documented monotonicity caveats during updates.
- Risks: heavy dependence on lock/seqcount pairing and careful offset math; fast readers can observe temporary ordering anomalies; suspend/resume has multiple clock-source fallback paths; crosstimestamp conversion can fail on clocksource changes or overflow; auxiliary clocks add parallel timekeeper state that must track core clocksource changes.
- Study notes: good anchor functions are `tk_setup_internals()`, `timekeeping_update_from_shadow()`, `__timekeeping_advance()`, and `__do_adjtimex()`. The multigrain floor (`mg_floor`) is filesystem-oriented and intentionally not a general timestamp API.

## `sources/bpf-next/kernel/time/timekeeping.h`
- Purpose: narrow internal header for `kernel/time/` cross-file interfaces.
- Important symbols: declarations for `ktime_get_update_offsets_now()`, `ktime_expiry_to_cycles()`, `timekeeping_valid_for_hres()`, `timekeeping_max_deferment()`, `timekeeping_warp_clock()`, suspend/resume hooks, `update_process_times()`, `do_timer()`, `update_wall_time()`, and globals `jiffies_lock`, `jiffies_seq`.
- Dependencies: `enum clocksource_ids`, `ktime_t`, `raw_spinlock_t`, `seqcount_raw_spinlock_t`.
- Integration role: links timer/tick code with timekeeping core without exposing full internal structs.
- Risks: this is intentionally small, so semantic understanding depends on implementations elsewhere; `CS_NAME_LEN` is defined here but not used in the visible subset.
- Study notes: the header delineates the public internal contract for timekeeping/timer interaction.

## `sources/bpf-next/kernel/time/timekeeping_debug.c`
- Purpose: debugfs and per-CPU accounting support for suspend-time histograms and multigrain floor swap counts.
- Important symbols: per-CPU `timekeeping_mg_floor_swaps`, `sleep_time_bin[]`, `tk_debug_account_sleep_time()`, `timekeeping_get_mg_floor_swaps()`, debugfs show/init helpers.
- Configuration: meaningful only with `CONFIG_DEBUG_FS`; paired inline stubs live in `timekeeping_internal.h`.
- Dependencies: `debugfs`, `seq_file`, PM debug logging, and callers in `timekeeping.c` that record sleep intervals or increment mg-floor swaps.
- Integration role: optional observability layer, not part of timing logic. It exposes `/sys/kernel/debug/sleep_time`-style data through `debugfs_create_file("sleep_time", ...)`.
- Risks: histogram bins are coarse powers-of-two by seconds; counts are plain globals/per-CPU sums without extra locking, acceptable for debug but not precise telemetry.
- Study notes: `fls(t->tv_sec)` chooses the bin, capped to `NUM_BINS - 1`; negative or invalid durations are filtered before this layer by `__timekeeping_inject_sleeptime()`.

## `sources/bpf-next/kernel/time/timekeeping_internal.h`
- Purpose: private helper header for timekeeping internals and debug hooks.
- Important symbols: `clocksource_delta()` overflow/backwards-motion clamp, debug declarations/stubs for `timekeeping_mg_floor_swaps` and `tk_debug_account_sleep_time()`, lock serialization helpers, `ktime_get_ntp_seconds()`.
- Configuration: `CONFIG_DEBUG_FS` selects real per-CPU accounting declarations versus no-op stubs.
- Dependencies: `clocksource.h`, `spinlock.h`, `time.h`.
- Integration role: shared low-level utilities between `timekeeping.c` and `timekeeping_debug.c`.
- Risks: `clocksource_delta()` silently returns `0` when delta exceeds `max_delta`; callers must treat that as a safety clamp, not a real absence of elapsed time.
- Study notes: this header is small but central to the “don’t go backwards” policy in time accumulation.

## `sources/bpf-next/kernel/time/timer.c`
- Purpose: kernel timer wheel implementation plus timer lifecycle APIs (`add_timer`, `mod_timer`, delete/shutdown variants), nohz interactions, CPU migration, and per-tick processing.
- Important symbols: global `jiffies_64`; timer wheel geometry macros (`LVL_*`, `WHEEL_*`); per-CPU `struct timer_base`; `__mod_timer()`, `add_timer*()`, `timer_delete*()`, `timer_shutdown*()`, `__run_timers()`, `run_timer_softirq()`, `update_process_times()`, CPU hotplug helpers, `timers_init()`.
- Configuration gates: `CONFIG_NO_HZ_COMMON`, `CONFIG_SMP`, `CONFIG_SYSCTL`, `CONFIG_DEBUG_OBJECTS_TIMERS`, `CONFIG_PREEMPT_RT`, `CONFIG_HOTPLUG_CPU`, `CONFIG_IRQ_WORK`, `CONFIG_POSIX_TIMERS`. Behavior changes materially across these branches.
- Dependencies: softirq framework, hrtimer queues, tick/nohz APIs, timer migration support, tracepoints, lockdep/debugobjects, scheduler tick accounting, POSIX CPU timers.
- Integration role: handles low-resolution timeout timers in jiffies; `timekeeping.h` supplies `update_process_times()`/`do_timer()` linkage, while tick code and hrtimer code coordinate wakeups and nohz behavior.
- Risks: correctness is highly concurrent; base migration and `TIMER_MIGRATING` handling are subtle; timer deletion semantics differ sharply between plain delete, sync delete, shutdown, and shutdown_sync; wheel intentionally trades exactness for batching/granularity, so long expiries can be force-expired at capped range.
- Study notes: start with `struct timer_base`, `calc_wheel_index()`, `__mod_timer()`, and `__run_timers()`. The comments are unusually valuable and explain why this wheel omits cascading.

## `sources/bpf-next/kernel/time/timer_list.c`
- Purpose: diagnostic dumping of active hrtimers and tick devices via `/proc/timer_list` and SysRq-Q.
- Important symbols: `struct timer_list_iter`, `SEQ_printf()`, `print_timer()`, `print_active_timers()`, `print_cpu()`, `print_tickdevice()`, `sysrq_timer_list_show()`, procfs seq operations.
- Configuration gates: `CONFIG_PROC_FS` for `/proc/timer_list`; `CONFIG_GENERIC_CLOCKEVENTS` and `CONFIG_TICK_ONESHOT` expand dump content.
- Dependencies: hrtimer per-CPU bases, tick device APIs, procfs/seq_file, kallsyms for `%ps`, watchdog touch helpers.
- Integration role: read-only observability tool for timer and clockevent state; useful when studying live kernel timing behavior rather than implementing it.
- Risks: deliberately uses unlock/relock while iterating active timers, so output is best-effort and may be stale; O(N^2) traversal is explicitly accepted for diagnostics.
- Study notes: this file reports hrtimers and tick devices, not the low-resolution timer wheel buckets from `timer.c`; that distinction matters when correlating runtime dumps with timer subsystems.
