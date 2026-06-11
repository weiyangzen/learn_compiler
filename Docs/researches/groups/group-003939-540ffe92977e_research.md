## `sources/bpf-next/kernel/time/posix-cpu-timers.c`
- Purpose: implements POSIX CPU-time clocks/timers for per-thread and per-process CPU accounting, including `clock_gettime`, `timer_create/set/get/del`, CPU-clock `nanosleep`, RLIMIT integration, and expiry handling.
- Important symbols/config: `posix_cputimers_group_init()`, `update_rlimit_cpu()`, `pid_for_clock()`, `cpu_clock_sample[_group]()`, `posix_cpu_timer_set()/get()/del()/rearm()`, `run_posix_cpu_timers()`, `handle_posix_cpu_timers()`, `set_process_cpu_timer()`. `CONFIG_POSIX_CPU_TIMERS_TASK_WORK` switches expiry from interrupt context to task-work context and adds wait/synchronization helpers.
- Dependencies: uses scheduler CPU accounting (`task_cputime`, `thread_group_cputime`, `task_sched_runtime`), timerqueue helpers, sighand locking, RCU lookup, tick dependency APIs (`tick_dep_set_*`, `tick_dep_clear_*`), signal delivery (`send_signal_locked`, `posix_timer_queue_signal`), and `k_clock` registration via `clock_posix_cpu`, `clock_process`, `clock_thread`.
- Integration role: this is the CPU-clock backend referenced by `posix-timers.c` for negative `clockid_t` CPU clocks and the public process/thread CPU clocks. It also feeds NO_HZ/full-dynticks by asserting tick dependencies when CPU timers are active.
- Risks: heavy concurrency surface around `it_lock`, `sighand->siglock`, RCU task lifetime, and `timer->it.cpu.firing`; subtle distinctions between armed/disarmed/SIGNAL-pending/SIGEV_NONE semantics; expiry-cache correctness (`base->nextevt`) is critical for fastpath and for disabling costly group accounting; immediate-fire paths after `timer_set` can surprise readers.
- Study notes: trace `posix_cpu_timer_set()` with `common_timer_set()` in `posix-timers.c`; compare thread vs group sampling paths; pay attention to how RLIMIT_CPU/RLIMIT_RTTIME share the same expiry caches and signal paths as POSIX timers.

## `sources/bpf-next/kernel/time/posix-stubs.c`
- Purpose: provides minimal POSIX clock syscall stubs when `CONFIG_POSIX_TIMERS=n`.
- Important symbols/config: syscall implementations for `clock_settime`, `clock_gettime`, `clock_getres`, `clock_nanosleep`, plus 32-bit compat variants under `CONFIG_COMPAT_32BIT_TIME`. Only `CLOCK_REALTIME`, `CLOCK_MONOTONIC`, and `CLOCK_BOOTTIME` are accepted.
- Dependencies: timekeeping APIs (`ktime_get_*`, `do_sys_settimeofday64`, `hrtimer_nanosleep`), time namespaces (`timens_add_*`, `timens_ktime_to_host`), userspace marshaling helpers (`get_timespec64`, `put_timespec64`, old-timespec helpers).
- Integration role: preserves basic userspace ABI for common clocks even without full POSIX timer infrastructure; notably does not expose timer_create/set/delete or CPU clocks.
- Risks: behavior is intentionally incomplete; callers expecting richer POSIX clock/timer support get `-EINVAL`. Namespace handling exists only where explicitly coded.
- Study notes: useful contrast file for understanding which semantics belong to full POSIX timers versus generic hrtimer-based sleep/gettime support.

## `sources/bpf-next/kernel/time/posix-timers.c`
- Purpose: core POSIX clocks/timers implementation: timer object lifetime, ID allocation/hash lookup, syscalls, common hrtimer-backed timer behavior, clock dispatch, and clock table registration.
- Important symbols/config: timer hash infrastructure (`timer_hash_bucket`, `posix_timer_add()`, `lock_timer()`), `struct k_clock` backends, syscall bodies (`timer_create`, `timer_settime`, `timer_gettime`, `timer_delete`, `clock_*`), `common_timer_*()` helpers, `clockid_to_kclock()`, `posixtimer_init()`. Compat syscalls gated by `CONFIG_COMPAT` / `CONFIG_COMPAT_32BIT_TIME`; aux clocks by `CONFIG_POSIX_AUX_CLOCKS`.
- Dependencies: relies on `posix-timers.h` interface, hrtimer core, signal queueing/refcount helpers (`posixtimer_send_sigqueue`, `posixtimer_putref`, `posixtimer_valid`), time namespace conversion, alarm/dynamic/CPU clock backends declared externally.
- Integration role: central dispatcher connecting syscall ABI to clock-specific backends. Negative clock IDs route to `clock_posix_cpu` or `clock_posix_dynamic`; normal IDs index `posix_clocks[]`.
- Risks: timer lifetime is subtle. Hash insertion happens before full initialization, with low-bit tagging in `it_signal` to block premature lookup; deletion is multi-phase and must synchronize with queued signals and RCU. `timer_settime` retry loops depend on `timer_wait_running()` correctness to avoid races with in-flight callbacks.
- Study notes: read together with `posix-timers.h` first, then follow `do_timer_create()`, `lock_timer()`, and `posix_timer_delete()`; the `k_clock` vtable is the main abstraction boundary.

## `sources/bpf-next/kernel/time/posix-timers.h`
- Purpose: internal header defining the POSIX timer backend interface used by `posix-timers.c` and clock-specific implementations.
- Important symbols/config: `TIMER_RETRY`, `enum posix_timer_state`, and `struct k_clock` function table (`clock_get*`, `clock_set`, `clock_adj`, `timer_*`, `nsleep`).
- Dependencies: assumes `struct k_itimer`, `timespec64`, `itimerspec64`, and `__kernel_timex` from surrounding kernel headers.
- Integration role: standardizes how realtime/monotonic/CPU/dynamic/alarm clocks plug into the generic POSIX timer core.
- Risks: missing or inconsistent backend methods change syscall support surface (`NULL` means `-EINVAL`/`-EOPNOTSUPP` in callers). Semantics of `timer_arm`, `timer_try_to_cancel`, and `timer_wait_running` are especially concurrency-sensitive.
- Study notes: this is the contract to keep in mind while reading both `posix-timers.c` and `posix-cpu-timers.c`.

## `sources/bpf-next/kernel/time/sched_clock.c`
- Purpose: extends a hardware or jiffy-based scheduler clock into a stable 64-bit nanosecond `sched_clock()` with wrap handling and suspend/resume support.
- Important symbols/config: `struct clock_data`, `sched_clock_register()`, `__sched_clock()`, `sched_clock()`, `update_sched_clock()`, `sched_clock_poll()`, `generic_sched_clock_init()`, suspend/resume hooks. `irqtime` module/core param controls IRQ time accounting enablement threshold.
- Dependencies: clocksource math helpers (`clocks_calc_mult_shift`, `clocks_calc_max_nsecs`), seqcount latch for NMI-safe readers, hrtimer polling, syscore suspend/resume registration.
- Integration role: provides the scheduler/runtime clock used elsewhere, including CPU clock resolution assumptions in POSIX CPU timers and idle/nohz accounting in tick code.
- Risks: correctness depends on atomic update of epoch/mult/shift pairs via seqcount latch; bad registration parameters can degrade precision or wrap interval. Suspend path temporarily swaps in `suspended_sched_clock_read()` and must restore epoch correctly on resume.
- Study notes: focus on the double-buffered `read_data[2]` plus `seqcount_latch` pattern; it is a reusable kernel design for lockless readers under NMI constraints.

## `sources/bpf-next/kernel/time/sleep_timeout.c`
- Purpose: implements internal sleep primitives built on jiffies timers and hrtimers: `schedule_timeout*`, `schedule_hrtimeout*`, `msleep*`, and `usleep_range_state()`.
- Important symbols/config: stack-based `struct process_timer`, `schedule_timeout()`, `schedule_timeout_interruptible/killable/uninterruptible/idle()`, `schedule_hrtimeout_range_clock()`, `msleep()`, `msleep_interruptible()`, `usleep_range_state()`.
- Dependencies: scheduler state transitions (`__set_current_state`), classic timer wheel (`timer_setup_on_stack`, `add_timer`, `timer_delete_sync`), hrtimer sleeper helpers, jiffies conversion helpers, signal pending checks.
- Integration role: common blocking/sleep substrate used throughout the kernel; contrasts with POSIX user-facing sleep syscalls, which eventually use hrtimer sleep too.
- Risks: caller state matters; `schedule_timeout()` itself does not set sleep state. Stack timer lifetime is carefully managed with `*_on_stack` helpers. `usleep_range_state()` loops until minimum sleep elapsed, so wakeups can repeat.
- Study notes: use this as the kernel-internal analogue to `clock_nanosleep`; it highlights the difference between scheduler state control and timer backend choice.

## `sources/bpf-next/kernel/time/test_udelay.c`
- Purpose: debugfs-backed test module for measuring `udelay()` accuracy.
- Important symbols/config: `DEBUGFS_FILENAME`, `udelay_test_single()`, `udelay_test_show()`, `udelay_test_write()`, `udelay_test_debugfs_ops`, module init/exit. Default iterations via `DEFAULT_ITERATIONS`.
- Dependencies: `debugfs`, `ktime_get_ns`, `udelay`, `seq_file`, userspace copy/parsing, module lifecycle.
- Integration role: standalone diagnostic tooling for busy-wait calibration rather than production timing code.
- Risks: test quality depends on system load and timestamp source; result formatting uses integer math and a very small allowed-fast threshold (`0.5%`). Negative or zero `usecs` are accepted as control input and alter behavior.
- Study notes: useful for understanding how kernel timing self-tests expose knobs/results through debugfs without introducing complex infrastructure.

## `sources/bpf-next/kernel/time/tick-broadcast-hrtimer.c`
- Purpose: implements an hrtimer-backed pseudo clock-event device for broadcast tick delivery.
- Important symbols/config: global `bctimer`, `bc_shutdown()`, `bc_set_next()`, `ce_broadcast_hrtimer`, `bc_handler()`, `tick_setup_hrtimer_broadcast()`.
- Dependencies: hrtimer core, clockevents registration, broadcast coordination via `tick-broadcast.c`.
- Integration role: alternative broadcast backend when a real hardware broadcast device is absent or unsuitable; advertises `CLOCK_EVT_FEAT_HRTIMER`.
- Risks: callback migration/cancellation constraints are central. Comments document why `hrtimer_cancel()` cannot be used while holding broadcast locks. `bc->bound_on` is derived from hrtimer base placement and matters for idle decisions.
- Study notes: read together with `tick-broadcast.c`’s `broadcast_needs_cpu()` and oneshot paths to understand why hrtimer-backed broadcast has extra “CPU must stay awake” cases.

## `sources/bpf-next/kernel/time/tick-broadcast.c`
- Purpose: manages broadcast tick delivery for CPUs whose local clockevent stops in idle or is otherwise unusable, in both periodic and oneshot modes.
- Important symbols/config: global broadcast device/masks, `tick_install_broadcast_device()`, `tick_device_uses_broadcast()`, `tick_broadcast_control()`, periodic handler `tick_handle_periodic_broadcast()`, oneshot machinery under `CONFIG_TICK_ONESHOT` including `tick_handle_oneshot_broadcast()`, `__tick_broadcast_oneshot_control()`, `tick_broadcast_switch_to_oneshot()`.
- Dependencies: clockevent core, cpumask operations, per-CPU `tick_cpu_device`, optional per-CPU oneshot wakeup devices, SMP/IRQ affinity, hrtimer broadcast backend.
- Integration role: mediates between local tick devices and a shared broadcast source; essential for deep idle, C3STOP hardware, and NOHZ oneshot operation.
- Risks: highly stateful mask manipulation (`tick_broadcast_mask`, `_oneshot_mask`, `_pending_mask`, `_force_mask`) and lock ordering around `tick_broadcast_lock`; hrtimer-based broadcast introduces starvation/ping-pong avoidance logic; hotplug/offline paths must not leave CPUs stranded.
- Study notes: the periodic path is simpler; the oneshot section contains most of the tricky logic and is worth tracing separately.

## `sources/bpf-next/kernel/time/tick-common.c`
- Purpose: core tick-device management for periodic mode, device replacement, broadcast interplay, suspend/resume, and timekeeping-CPU ownership.
- Important symbols/config: per-CPU `tick_cpu_device`, `tick_next_period`, `tick_do_timer_cpu`, `tick_periodic()`, `tick_handle_periodic()`, `tick_setup_periodic()`, `tick_setup_device()`, `tick_check_new_device()`, hotplug helpers, `tick_freeze()/tick_unfreeze()` under `CONFIG_SUSPEND`.
- Dependencies: clockevents layer, broadcast helpers from `tick-broadcast.c`, oneshot helpers from `tick-oneshot.c`, jiffies/timekeeping locks, `sched_clock_suspend/resume()`, `hrtimers_resume_local()`.
- Integration role: central coordinator for selecting a local tick device and choosing periodic vs oneshot/broadcast behavior. Also owns handoff of `do_timer()` responsibility across CPUs.
- Risks: incorrect `tick_do_timer_cpu` transitions can stall timekeeping or duplicate updates; device replacement must preserve handler/next-event state; suspend/freeze paths intentionally rely on “no concurrency” assumptions and lockdep annotations.
- Study notes: read before `tick-oneshot.c` and `tick-sched.c`; it sets the overall model for how the kernel chooses and reprograms tick devices.

## `sources/bpf-next/kernel/time/tick-internal.h`
- Purpose: internal declarations/macros tying together tick, clockevents, NO_HZ, broadcast, and timer internals.
- Important symbols/config: `TICK_DO_TIMER_NONE/BOOT`, declarations for tick device state/functions, `tick_device_is_functional()`, broadcast and oneshot APIs, NO_HZ interfaces, timer/clock_was_set helpers, `JIFFIES_SHIFT`.
- Dependencies: includes `timekeeping.h` and `tick-sched.h`, plus clockevent types from `<linux/tick.h>`.
- Integration role: shared private header across the `kernel/time/tick-*` implementation set.
- Risks: compile-time behavior changes significantly with `CONFIG_GENERIC_CLOCKEVENTS`, `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST`, `CONFIG_TICK_ONESHOT`, `CONFIG_NO_HZ_*`; many functions collapse to stubs, so callsites must be robust to feature exclusion.
- Study notes: this is the roadmap for cross-file relationships; the `#ifdef` structure shows which modules own which responsibilities.

## `sources/bpf-next/kernel/time/tick-legacy.c`
- Purpose: fallback timer-tick entry point for architectures not using generic clockevents.
- Important symbols/config: single exported function `legacy_timer_tick(unsigned long ticks)`.
- Dependencies: jiffies/timekeeping (`do_timer`, `update_wall_time`), scheduler accounting (`update_process_times`), profiling (`profile_tick`), IRQ register inspection.
- Integration role: minimal legacy bridge that advances timekeeping and process accounting without the generic tick device framework.
- Risks: limited feature set by design; all callers must ensure interrupts are disabled and pass correct elapsed-tick counts.
- Study notes: useful baseline for comparing against the much richer generic tick path in `tick-common.c` and `tick-sched.c`.

## `sources/bpf-next/kernel/time/tick-oneshot.c`
- Purpose: handles switching local clockevent devices into oneshot mode and programming per-CPU next-event deadlines.
- Important symbols/config: `tick_program_event()`, `tick_resume_oneshot()`, `tick_setup_oneshot()`, `tick_switch_to_oneshot()`, `tick_oneshot_mode_active()`, `tick_init_highres()` under `CONFIG_HIGH_RES_TIMERS`.
- Dependencies: per-CPU `tick_cpu_device`, clockevents state machine, broadcast switch helper `tick_broadcast_switch_to_oneshot()`, high-res handler `hrtimer_interrupt`.
- Integration role: narrow layer between generic tick core and hardware clockevents when the system moves from periodic ticking to oneshot/highres/nohz operation.
- Risks: `KTIME_MAX` and `CLOCK_EVT_STATE_ONESHOT_STOPPED` have special semantics; callers must distinguish “device absent/unusable” from normal reprogramming failure. Switching to oneshot updates both local and broadcast state.
- Study notes: this file is intentionally small; it becomes clearer after reading how `tick-common.c` chooses modes and how `tick-sched.c` drives future deadlines.

## `sources/bpf-next/kernel/time/tick-sched.c`
- Purpose: implements scheduler-tick emulation and NO_HZ/full-dynticks behavior, including jiffies updates during idle, stopping/restarting the tick, idle-time accounting, and full-dynticks dependency tracking.
- Important symbols/config: per-CPU `tick_sched`, `tick_do_update_jiffies64()`, `tick_nohz_handler()`, `tick_nohz_next_event()`, `tick_nohz_stop_tick()`, `tick_nohz_idle_enter/exit/stop_tick/restart_tick()`, `tick_setup_sched_timer()`, `tick_check_oneshot_change()`. `CONFIG_NO_HZ_COMMON` gates core idle-tick stop logic; `CONFIG_NO_HZ_FULL` adds dependency masks and kick machinery.
- Dependencies: jiffies/timekeeping internals, per-CPU tick devices, hrtimer backend, RCU/arch/irq_work checks, scheduler accounting, POSIX timer tick dependencies, CPU masks, hotplug.
- Integration role: main policy engine deciding when the periodic tick can be suppressed and how to maintain correctness for timekeeping, timers, accounting, and watchdogs while idle or in full dynticks mode.
- Risks: extremely concurrency-sensitive. `tick_do_timer_cpu` handoff, stale-jiffies fallback updates, timer-base idle marking, and full-dynticks dependency masks must all agree or the system can lose ticks or wake too often. The code also mixes low-res and high-res paths carefully.
- Study notes: break study into layers: jiffies update path, idle enter/exit path, full-dynticks dependency/kick path, then oneshot/nohz activation. The comments are unusually valuable here.

## `sources/bpf-next/kernel/time/tick-sched.h`
- Purpose: internal definitions for `tick_sched` state and tick-device mode.
- Important symbols/config: `enum tick_device_mode`, `struct tick_device`, `TS_FLAG_*` bit definitions, `struct tick_sched` fields, prototypes for `tick_setup_sched_timer()`, `tick_sched_timer_dying()`, and broadcast-oneshot control.
- Dependencies: hrtimer types, broadcast config guards.
- Integration role: shared state contract between `tick-common.c`, `tick-oneshot.c`, and `tick-sched.c`.
- Risks: many fields are updated in interrupt-disabled contexts or under seqcount/atomic rules; readers need to respect those access patterns from the implementation files.
- Study notes: use this as a field map while tracing `tick-sched.c`; the comments capture which fields belong to idle entry, tick stop, idle exit, and full-dynticks logic.
