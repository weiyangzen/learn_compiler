# Research: sources/bpf-next/drivers/clocksource/timer-rtl-otto.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-rtl-otto.c`
Implements Realtek Otto per-CPU timers plus one extra timer used as a stable clocksource. Important symbols are per-CPU `rttm_to`, `rttm_bounce_timer()` workaround for missed interrupts near expiry, `rttm_enable_clocksource()`, `rttm_cpu_starting()`, and `struct rttm_cs`; dependencies are `timer-of.h`, CPU hotplug, per-CPU IRQs, and a normalized `RTTM_TICKS_PER_SEC` derived from the LXB clock. Integration role: first `num_possible_cpus()` timer channels become local event devices, channel `n+1` becomes the global clocksource/sched_clock. Risks/study notes: the bounce workaround is hardware-specific and critical, divisor programming assumes the clock divides cleanly to 3.125 MHz, and probe rollback only cleans per-CPU timers initialized before failure.
