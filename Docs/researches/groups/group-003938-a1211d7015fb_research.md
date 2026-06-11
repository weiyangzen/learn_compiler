## `sources/bpf-next/kernel/time/alarmtimer.c`
- Purpose: wraps `hrtimer` with suspend-aware wakeup behavior. Active alarms live in per-type `alarm_base` timerqueues and, when `CONFIG_RTC_CLASS` is enabled, suspend code programs an RTC alarm so suspend can be interrupted by the earliest pending alarm.
- Important symbols/config:
  - `alarm_bases[ALARM_NUMTYPE]`: per alarm type state with lock, `timerqueue_head`, time readers, and backing `clockid_t`.
  - Exported API: `alarm_init()`, `alarm_start()`, `alarm_start_relative()`, `alarm_restart()`, `alarm_try_to_cancel()`, `alarm_cancel()`, `alarm_forward()`, `alarm_forward_now()`, `alarm_expires_remaining()`, `alarmtimer_get_rtcdev()`.
  - `CONFIG_POSIX_TIMERS`: exposes `alarm_clock` (`struct k_clock`) for `CLOCK_REALTIME_ALARM` / `CLOCK_BOOTTIME_ALARM`, plus `clock_nanosleep()` support and restart-block handling.
  - `CONFIG_RTC_CLASS`: RTC device discovery via class interface, suspend/resume hooks, `rtctimer` programming, module ref pinning on selected RTC.
- Dependencies/integration:
  - Built directly on `hrtimer`, `timerqueue`, RTC core, PM wakeup APIs, and POSIX timer core (`k_itimer`, `common_timer_*`).
  - Uses time namespaces for absolute alarm sleep conversion (`timens_ktime_to_host`) and namespace-aware reads (`get_timespec` callbacks).
  - Registers a platform driver/device pair named `"alarmtimer"` only to hook PM suspend/resume.
- Risks/study notes:
  - Queue state is duplicated between `alarm->state` and the embedded `hrtimer`; correctness depends on taking `base->lock` around both queue and hrtimer operations.
  - Suspend path only arms the earliest pending alarm and rejects suspend for near-term expiries (`< 2s`) with `-EBUSY`.
  - Freezer-specific state (`freezer_delta`, `freezer_expires`, `freezer_alarmtype`) is a separate side channel for restartable alarm sleeps during task freezing.

## `sources/bpf-next/kernel/time/clockevents.c`
- Purpose: manages registration, state transitions, programming, replacement, unbinding, suspend/resume, and sysfs exposure of clock event devices.
- Important symbols/config:
  - Global lists: `clockevent_devices`, `clockevents_released`; protected by `clockevents_lock` and `clockevents_mutex`.
  - Exported API: `clockevent_delta2ns()`, `clockevents_unbind_device()`, `clockevents_register_device()`, `clockevents_config_and_register()`.
  - State machine helpers: `__clockevents_switch_state()`, `clockevents_switch_state()`, `clockevents_shutdown()`, `clockevents_program_event()`.
  - `CONFIG_GENERIC_CLOCKEVENTS_MIN_ADJUST`: adaptive growth of `min_delta_ns` after repeated programming failures.
  - `CONFIG_GENERIC_CLOCKEVENTS_COUPLED`: optional clocksource-coupled programming path via `ktime_expiry_to_cycles()` and `set_next_coupled`.
  - `CONFIG_SYSFS`: per-CPU and broadcast sysfs devices exposing current and unbindable clockevent devices.
- Dependencies/integration:
  - Tightly coupled to tick code via `tick_check_new_device()`, `tick_install_replacement()`, `tick_broadcast_*()`, `tick_shutdown()`, and `per_cpu(tick_cpu_device, cpu)`.
  - Device registration expects drivers to provide `set_next_event`, state callbacks, masks, and frequency/min/max tick data.
- Risks/study notes:
  - `clockevents_program_event()` is the core timing path: converts absolute `ktime_t` to device cycles, clamps against min/max delta, and can force a minimum-delay programming fallback.
  - Unbind flow is SMP-sensitive: remote CPU callback may replace an in-use per-CPU device before removal.
  - Frequency updates must run on the owning CPU for per-CPU devices; broadcast devices are handled specially.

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

## `sources/bpf-next/kernel/time/hrtimer.c`
- Purpose: core high-resolution timer engine for per-CPU timer queues, highres interrupt delivery, softirq-backed timers, nanosleep, migration, and timer reprogramming.
- Important symbols/config:
  - Per-CPU `hrtimer_bases` contains eight clock bases (hard/soft variants for MONOTONIC, REALTIME, BOOTTIME, TAI) and the CPU-wide lock/state.
  - Exported API includes `ktime_add_safe()`, `hrtimer_setup()`, `hrtimer_setup_on_stack()`, `hrtimer_start_range_ns()`, `hrtimer_try_to_cancel()`, `hrtimer_cancel()`, `__hrtimer_get_remaining()`, `hrtimer_cb_get_time()`, `hrtimer_sleeper_start_expires()`, `hrtimer_setup_sleeper_on_stack()`, `destroy_hrtimer_on_stack()`, `hrtimer_forward()`.
  - `CONFIG_HIGH_RES_TIMERS`: enables hardware reprogramming via `tick_program_event()`, highres interrupt handler `hrtimer_interrupt()`, runtime highres switch, and exported `hrtimer_resolution`.
  - `CONFIG_SMP`/`CONFIG_NO_HZ_COMMON`: remote-base migration, target CPU selection, retrigger IPIs on time-set, offline CPU migration.
  - `CONFIG_PREEMPT_RT`: moves most timers to softirq context by default and adds wait logic to avoid cancellation-induced priority inversion.
  - Syscall ABI: `nanosleep` / `nanosleep_time32`.
- Dependencies/integration:
  - Uses `timerqueue_linked_*`, tick internals, tracepoints, debug objects, restart blocks, scheduler sleep/wakeup paths, and timekeeping offset refresh.
  - Serves as substrate for alarmtimers, POSIX timers, `itimer`, and RTC/NTP sync hrtimers elsewhere in this directory.
- Risks/study notes:
  - There are two separate state models: queue membership (`timer->is_queued`) and callback-running state (`base->running == timer`), coordinated with seqcounts to make `hrtimer_active()` lockless and false-negative resistant.
  - Reprogramming logic is deliberately conservative around deferred rearms, remote CPUs, lazy timers, and hang detection.
  - Relative `CLOCK_REALTIME` timers are normalized to `CLOCK_MONOTONIC` at setup for POSIX semantics.
  - The code path split between hard timers and soft timers is central for understanding PREEMPT_RT behavior.

## `sources/bpf-next/kernel/time/itimer.c`
- Purpose: implements legacy interval timer syscalls and signal-driven restart behavior for `ITIMER_REAL`, `ITIMER_VIRTUAL`, and `ITIMER_PROF`.
- Important symbols/config:
  - Syscall ABI: `getitimer`, `setitimer`, compat variants, and legacy `alarm` when `__ARCH_WANT_SYS_ALARM`.
  - `ITIMER_REAL` uses `current->signal->real_timer` (`hrtimer`) and `it_real_incr`.
  - CPU timers use `signal->it[CPUCLOCK_*]` and `set_process_cpu_timer()` / `thread_group_sample_cputime()`.
  - Exported integration points: `posixtimer_rearm_itimer()` and `it_real_fn()`.
- Dependencies/integration:
  - Built on hrtimer core for wall-clock timers and on POSIX CPU timer infrastructure for virtual/profiling timers.
  - Signal delivery path re-arms periodic `ITIMER_REAL` via `posixtimer_rearm_itimer()` instead of self-restart in callback.
- Risks/study notes:
  - `itimer_get_remtime()` intentionally treats pending-expired active timers as at least `1 usec`; user-visible remainder semantics are slightly non-intuitive but deliberate.
  - `do_setitimer()` loops around `hrtimer_try_to_cancel()` / `hrtimer_cancel_wait_running()` under `siglock`, so timer callback serialization matters.
  - The kernel still supports `setitimer(..., NULL, ...)` with a one-time warning, marked as a removable misfeature.

## `sources/bpf-next/kernel/time/jiffies.c`
- Purpose: provides the lowest-common-denominator jiffies-backed clocksource and jiffies/sysctl conversion helpers.
- Important symbols/config:
  - `clocksource_jiffies`: rating `1`, 32-bit mask, `read = jiffies_read`, `mult = TICK_NSEC << JIFFIES_SHIFT`.
  - Boot/default hooks: `core_initcall(init_jiffies_clocksource)`, weak `clocksource_default_clock()` returning jiffies.
  - `register_refined_jiffies(long cycles_per_second)`: creates slightly better `"refined-jiffies"` clocksource from platform frequency input.
  - Exported interfaces: `get_jiffies_64()` on 32-bit, `jiffies`, and proc conversion handlers like `proc_dointvec_jiffies()`, `proc_dointvec_userhz_jiffies()`, `proc_dointvec_ms_jiffies()`, `proc_doulongvec_ms_jiffies_minmax()`.
- Dependencies/integration:
  - Integrates with clocksource registration and proc sysctl conversion helpers.
  - Uses raw spinlock + seqcount for 64-bit jiffies reads on 32-bit systems.
- Risks/study notes:
  - This file is both a clocksource implementation and a unit conversion utility layer for sysctl values stored internally in jiffies.
  - Jiffies clocksource is intentionally low quality and unsuitable for high precision or tickless-friendly timing.

## `sources/bpf-next/kernel/time/namespace.c`
- Purpose: implements time namespace lifecycle, install/fork semantics, offset management, proc namespace operations, and host-time conversion helpers.
- Important symbols/config:
  - `do_timens_ktime_to_host()`: subtracts namespace offset for MONOTONIC/BOOTTIME(_ALARM) absolute times, clamping expired/overflow cases.
  - Namespace creation path: `clone_time_ns()`, `copy_time_ns()`, `free_time_ns()`.
  - Install/fork hooks: `timens_install()`, `timens_on_fork()`, `timens_commit()` call site linkage.
  - Proc-facing ops: `proc_timens_show_offsets()`, `proc_timens_set_offset()`, `timens_operations`, `timens_for_children_operations`.
  - Global writer lock: `DEFINE_MUTEX(timens_offset_lock)`.
- Dependencies/integration:
  - Depends on `user_namespace` accounting (`ucounts`), `nsproxy`, proc namespace framework, VDSO support helpers, and namespace tree bookkeeping.
  - Alarmtimer and other time syscalls consume namespace offsets via `timens_ktime_to_host()` and namespace-aware getters.
- Risks/study notes:
  - Offsets are mutable only until frozen; `proc_timens_set_offset()` refuses later writes with `-EACCES`.
  - `timens_install()` requires single-threaded task context plus `CAP_SYS_ADMIN` in both namespace hierarchies.
  - Only MONOTONIC and BOOTTIME offsets are configurable here; REALTIME is not namespaced in this code.

## `sources/bpf-next/kernel/time/namespace_internal.h`
- Purpose: small internal header for time namespace implementation sharing.
- Important symbols/config:
  - Declares `timens_offset_lock`.
  - Declares or stubs `timens_vdso_alloc_vvar_page()` / `timens_vdso_free_vvar_page()` depending on `CONFIG_TIME_NS_VDSO`.
- Dependencies/integration:
  - Included by namespace core and VDSO support code.
- Risks/study notes:
  - This header is intentionally minimal; the key design point is compile-time stubbing when VDSO time namespaces are disabled.

## `sources/bpf-next/kernel/time/namespace_vdso.c`
- Purpose: builds and manages per-time-namespace VVAR data so VDSO clock reads can apply namespace offsets in userspace.
- Important symbols/config:
  - `timens_setup_vdso_clock_data()`: writes `VDSO_CLOCKMODE_TIMENS` and fills per-clock offsets for MONOTONIC/RAW/COARSE and BOOTTIME/ALARM.
  - `timens_set_vvar_page()`: lazily freezes offsets and initializes namespace VVAR contents.
  - `vdso_join_timens()`: zaps VVAR mappings so faults rebuild them with time-namespace layout.
  - Exported integration helpers: `find_timens_vvar_page()`, `timens_commit()`, `timens_vdso_alloc_vvar_page()`, `timens_vdso_free_vvar_page()`.
- Dependencies/integration:
  - Uses VDSO datastore layout (`struct vdso_time_data`, `struct vdso_clock`), MM/VMA traversal, and special VVAR mapping detection.
  - Called from namespace install/fork path to synchronize MM mappings with namespace membership.
- Risks/study notes:
  - Layout intentionally swaps VVAR/TIMENS page positions for time-namespaced tasks; correctness relies on VDSO-side `clock_mode` detection.
  - `find_timens_vvar_page()` warns and returns `NULL` for remote access attempts, matching special-mapping protection assumptions.
  - Offsets become immutable once the VVAR page is initialized.

## `sources/bpf-next/kernel/time/ntp.c`
- Purpose: kernel NTP discipline engine: PLL/FLL state, leap seconds, PPS integration, `adjtimex`, and periodic RTC synchronization.
- Important symbols/config:
  - Core state container: `struct ntp_data tk_ntp_data[TIMEKEEPERS_MAX]`.
  - Exported/shared interfaces: `ntp_clear()`, `ntp_tick_length()`, `ntp_get_next_leap()`, `second_overflow()`, `ntp_adjtimex()`, `__hardpps()`, `ntp_init()`.
  - Boot param: `ntp_tick_adj=`.
  - `CONFIG_NTP_PPS`: PPS phase/frequency calibration, jitter/wander/error state, `STA_PPS*` handling, `__hardpps()`.
  - `CONFIG_GENERIC_CMOS_UPDATE` / `CONFIG_RTC_SYSTOHC`: 11-minute RTC sync via `sync_hrtimer` + freezable workqueue.
- Dependencies/integration:
  - Consumed by timekeeping core for tick-length updates and second-overflow processing.
  - Uses hrtimer for RTC sync scheduling, RTC class/legacy CMOS hooks for hardware clock updates, and audit hooks in `ntp_adjtimex()`.
- Risks/study notes:
  - `ntp_update_frequency()` and `second_overflow()` are the core state-advance routines: they convert NTP status into per-tick nanosecond adjustments.
  - Leap second state machine is explicit (`TIME_OK`, `TIME_INS`, `TIME_DEL`, `TIME_OOP`, `TIME_WAIT`) and only `TIMEKEEPER_CORE` exposes next-leap timing.
  - `adjtimex` mixes readback and mutation; `ADJ_ADJTIME` is handled separately from PLL/FLL updates.
  - PPS code separately disciplines phase (`REALTIME`) and frequency (`MONOTONIC_RAW`) and can directly override `time_freq`.

## `sources/bpf-next/kernel/time/ntp_internal.h`
- Purpose: internal header for NTP/timekeeping linkage.
- Important symbols/config:
  - Declares the internal NTP API used by timekeeping and related code: init/clear, tick length, leap queries, second overflow, `ntp_adjtimex()`, `__hardpps()`.
  - Conditionally exposes `ntp_notify_cmos_timer()` or a stub depending on RTC/CMOS sync config.
- Dependencies/integration:
  - Used by timekeeping-side code in this subsystem, not a user ABI header.
- Risks/study notes:
  - The header cleanly marks which NTP routines are optional behind RTC sync configs.

## `sources/bpf-next/kernel/time/posix-clock.c`
- Purpose: implements dynamic POSIX clock device registration and file-backed `clockid_t` operations.
- Important symbols/config:
  - File operations for `/dev/ptp*`-style dynamic clocks: `posix_clock_read`, `poll`, `ioctl`, `open`, `release`.
  - Registration API: `posix_clock_register()` / `posix_clock_unregister()`.
  - Dynamic clock dispatch helpers: `get_clock_desc()`, `pc_clock_adjtime()`, `pc_clock_gettime()`, `pc_clock_getres()`, `pc_clock_settime()`.
  - Exported `const struct k_clock clock_posix_dynamic` bridges POSIX timer core to fd-derived clocks.
- Dependencies/integration:
  - Uses `clockid_to_fd(id)` encoding, `struct posix_clock` ops table, `cdev_device_add()`, and `posix-timers.h` dynamic clock plumbing.
  - Open files carry a `posix_clock_context` in `private_data`; operations first resolve this to a non-zombie clock under `rwsem`.
- Risks/study notes:
  - The zombie mechanism is central: unregistered clocks remain safely rejectable for stale file descriptors via `get_posix_clock()`.
  - Permission checks for `clock_settime`/`clock_adjtime` are based on the file’s open mode (`FMODE_WRITE`), not capabilities in this layer.
  - `get_clock_desc()` validates the file really came from `posix_clock_open()`, preventing arbitrary-fd misuse.
