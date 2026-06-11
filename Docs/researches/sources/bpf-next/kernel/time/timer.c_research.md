# Research: sources/bpf-next/kernel/time/timer.c

Source group: `group-003940-4df7f1fc366c`
Grouped report: `Docs/researches/groups/group-003940-4df7f1fc366c_research.md`

## `sources/bpf-next/kernel/time/timer.c`
- Purpose: kernel timer wheel implementation plus timer lifecycle APIs (`add_timer`, `mod_timer`, delete/shutdown variants), nohz interactions, CPU migration, and per-tick processing.
- Important symbols: global `jiffies_64`; timer wheel geometry macros (`LVL_*`, `WHEEL_*`); per-CPU `struct timer_base`; `__mod_timer()`, `add_timer*()`, `timer_delete*()`, `timer_shutdown*()`, `__run_timers()`, `run_timer_softirq()`, `update_process_times()`, CPU hotplug helpers, `timers_init()`.
- Configuration gates: `CONFIG_NO_HZ_COMMON`, `CONFIG_SMP`, `CONFIG_SYSCTL`, `CONFIG_DEBUG_OBJECTS_TIMERS`, `CONFIG_PREEMPT_RT`, `CONFIG_HOTPLUG_CPU`, `CONFIG_IRQ_WORK`, `CONFIG_POSIX_TIMERS`. Behavior changes materially across these branches.
- Dependencies: softirq framework, hrtimer queues, tick/nohz APIs, timer migration support, tracepoints, lockdep/debugobjects, scheduler tick accounting, POSIX CPU timers.
- Integration role: handles low-resolution timeout timers in jiffies; `timekeeping.h` supplies `update_process_times()`/`do_timer()` linkage, while tick code and hrtimer code coordinate wakeups and nohz behavior.
- Risks: correctness is highly concurrent; base migration and `TIMER_MIGRATING` handling are subtle; timer deletion semantics differ sharply between plain delete, sync delete, shutdown, and shutdown_sync; wheel intentionally trades exactness for batching/granularity, so long expiries can be force-expired at capped range.
- Study notes: start with `struct timer_base`, `calc_wheel_index()`, `__mod_timer()`, and `__run_timers()`. The comments are unusually valuable and explain why this wheel omits cascading.
