# Research: sources/bpf-next/kernel/time/Kconfig

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/time/Kconfig`
- Purpose: Kconfig definitions for timer/timekeeping subsystem capabilities, internal selectors, and user-visible timer tick / high-resolution timer options.
- Important symbols/configuration: internal booleans like `CLOCKSOURCE_WATCHDOG`, `GENERIC_CLOCKEVENTS`, `TICK_ONESHOT`, `NO_HZ_COMMON`; user choices `HZ_PERIODIC`, `NO_HZ_IDLE`, `NO_HZ_FULL`; `HIGH_RES_TIMERS`; `POSIX_CPU_TIMERS_TASK_WORK`; `TIME_KUNIT_TEST`.
- Dependencies: many symbols are arch-selected; `NO_HZ_FULL` depends on `SMP`, `HAVE_CONTEXT_TRACKING_USER`, `HAVE_VIRT_CPU_ACCOUNTING_GEN`, and selects `IRQ_WORK`, `CPU_ISOLATION`, etc.
- Integration role: build-time feature graph controlling which timer core files and behaviors are present, including the tick model and context-tracking interactions.
- Risks: several options are internal and easy to misread as user choices; `NO_HZ_FULL` has nontrivial prerequisites and runtime boot-parameter expectations (`nohz_full=`).
- Study notes: useful anchor for understanding why code paths in `softirq.c`, timer code, or task_work depend on `IRQ_WORK`, `CONTEXT_TRACKING`, or forced task-work timer handling.
