# Research: sources/bpf-next/arch/powerpc/kernel/time.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/time.c`
- Purpose: central PowerPC timekeeping implementation: timebase clocksource, decrementer clockevents, delay loops, persistent clock glue, virtual CPU accounting, suspend IRQ handling, and frequency calibration.
- Important symbols/config: `clocksource_timebase`, `decrementer_clockevent`, per-CPU `decrementers_next_tb`, `timer_interrupt()`, `arch_irq_work_raise()`, `secondary_cpu_time_init()`, `time_init()`, `tb_to_ns()`, `sched_clock()`, `running_clock()`, `generic_calibrate_decr()`, `set_decrementer_max()`. Major feature splits include `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`, `CONFIG_IRQ_WORK`, `CONFIG_KVM_BOOK3S_HV_POSSIBLE`, `CONFIG_SUSPEND`, `CONFIG_RTC_DRV_GENERIC`.
- Dependencies: `get_tb()/set_dec()`, platform callbacks in `ppc_md`, firmware/device-tree frequency properties, VDSO shared data, clocksource/clockevent core, RTC helpers, and SPLPAR/PURR/SPURR facilities.
- Integration role: this is the architecture time core used by scheduler clock, delays, timer interrupts, CPU accounting, and suspend/resume flows. Secondary CPU init in `smp.c` calls back here.
- Risks: many correctness assumptions are documented: synchronized timebases on SMP, active decrementer width detection, irq-work delivery via decrementer, and TB failure mode (`tb_invalid`). Miscalibration affects nearly every timing subsystem.
- Study notes: read it in layers: hardware frequency discovery, conversion math (`div128_by_32`, `tb_to_ns_scale`), interrupt delivery, then accounting. The decrementer logic doubles as both clockevent device and irq-work kick mechanism.
