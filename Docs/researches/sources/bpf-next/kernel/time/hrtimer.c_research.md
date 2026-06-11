# Research: sources/bpf-next/kernel/time/hrtimer.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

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
