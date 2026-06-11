# Research: sources/bpf-next/drivers/clocksource/timer-econet-en751221.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-econet-en751221.c`
- Purpose: EcoNet EN751221 timer driver providing a shared 32-bit MMIO clocksource and one per-CPU one-shot clockevent per hardware timer.
- Important symbols: `reg_ctl()/reg_compare()/reg_count()`, `cevt_is_pending()`, `cevt_set_next_event()`, `cevt_init_cpu()`, `sched_clock_read()`, `timer_init()`.
- Dependencies/configuration: OF MMIO with one block per two CPUs, a DT clock for frequency, a percpu IRQ, and CPU hotplug. The visible hardware model is two compare/count pairs per control block.
- Integration role: `timer_init()` maps enough blocks for `num_possible_cpus()`, registers clocksource and sched_clock from timer 0, then `cevt_init()` requests a percpu IRQ and prepares one `clock_event_device` per possible CPU.
- Risks: new code date is 2025 and cleanup paths are sparse; blocks are sized by `NR_CPUS`/`num_possible_cpus()`, so topology assumptions matter. `cevt_set_next_event()` only does a simple late-programming check against half the minimum delta.
- Study notes: pending-state detection comes from control-register high bits. The IRQ handler clears an event by writing the current count back into the compare register.
