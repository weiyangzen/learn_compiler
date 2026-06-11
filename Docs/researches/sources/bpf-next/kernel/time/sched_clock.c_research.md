# Research: sources/bpf-next/kernel/time/sched_clock.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/sched_clock.c`
- Purpose: extends a hardware or jiffy-based scheduler clock into a stable 64-bit nanosecond `sched_clock()` with wrap handling and suspend/resume support.
- Important symbols/config: `struct clock_data`, `sched_clock_register()`, `__sched_clock()`, `sched_clock()`, `update_sched_clock()`, `sched_clock_poll()`, `generic_sched_clock_init()`, suspend/resume hooks. `irqtime` module/core param controls IRQ time accounting enablement threshold.
- Dependencies: clocksource math helpers (`clocks_calc_mult_shift`, `clocks_calc_max_nsecs`), seqcount latch for NMI-safe readers, hrtimer polling, syscore suspend/resume registration.
- Integration role: provides the scheduler/runtime clock used elsewhere, including CPU clock resolution assumptions in POSIX CPU timers and idle/nohz accounting in tick code.
- Risks: correctness depends on atomic update of epoch/mult/shift pairs via seqcount latch; bad registration parameters can degrade precision or wrap interval. Suspend path temporarily swaps in `suspended_sched_clock_read()` and must restore epoch correctly on resume.
- Study notes: focus on the double-buffered `read_data[2]` plus `seqcount_latch` pattern; it is a reusable kernel design for lockless readers under NMI constraints.
