# Research: sources/bpf-next/arch/arm/kernel/smp_twd.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/smp_twd.c`
- Purpose: per-CPU local timer (TWD) clockevent driver for supported ARM SMP platforms.
- Important symbols/config: `twd_base`, `twd_evt`, `twd_ppi`, `twd_timer_rate`, clockevent ops `twd_shutdown`, `twd_set_oneshot`, `twd_set_periodic`, `twd_set_next_event`, OF registration functions and `TIMER_OF_DECLARE` entries.
- Dependencies: percpu IRQs, clock framework, OF address/IRQ/clock helpers, CPU hotplug state registration.
- Integration role: exposes local timer PPIs as per-CPU clockevent devices, calibrates rate if not provided by clock framework, and updates frequency on CPU clock changes.
- Risks: calibration path depends on jiffies running; driver stores a single global `twd_base` and `twd_timer_rate`; timer availability and “always-on” behavior come from DT/clock wiring.
- Study notes: boot CPU setup may be deferred to `late_time_init` if calibration is needed.
