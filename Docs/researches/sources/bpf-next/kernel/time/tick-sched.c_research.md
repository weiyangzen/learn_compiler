# Research: sources/bpf-next/kernel/time/tick-sched.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/tick-sched.c`
- Purpose: implements scheduler-tick emulation and NO_HZ/full-dynticks behavior, including jiffies updates during idle, stopping/restarting the tick, idle-time accounting, and full-dynticks dependency tracking.
- Important symbols/config: per-CPU `tick_sched`, `tick_do_update_jiffies64()`, `tick_nohz_handler()`, `tick_nohz_next_event()`, `tick_nohz_stop_tick()`, `tick_nohz_idle_enter/exit/stop_tick/restart_tick()`, `tick_setup_sched_timer()`, `tick_check_oneshot_change()`. `CONFIG_NO_HZ_COMMON` gates core idle-tick stop logic; `CONFIG_NO_HZ_FULL` adds dependency masks and kick machinery.
- Dependencies: jiffies/timekeeping internals, per-CPU tick devices, hrtimer backend, RCU/arch/irq_work checks, scheduler accounting, POSIX timer tick dependencies, CPU masks, hotplug.
- Integration role: main policy engine deciding when the periodic tick can be suppressed and how to maintain correctness for timekeeping, timers, accounting, and watchdogs while idle or in full dynticks mode.
- Risks: extremely concurrency-sensitive. `tick_do_timer_cpu` handoff, stale-jiffies fallback updates, timer-base idle marking, and full-dynticks dependency masks must all agree or the system can lose ticks or wake too often. The code also mixes low-res and high-res paths carefully.
- Study notes: break study into layers: jiffies update path, idle enter/exit path, full-dynticks dependency/kick path, then oneshot/nohz activation. The comments are unusually valuable here.
