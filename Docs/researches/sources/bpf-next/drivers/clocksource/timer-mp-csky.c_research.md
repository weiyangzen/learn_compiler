# Research: sources/bpf-next/drivers/clocksource/timer-mp-csky.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-mp-csky.c`
Implements the C-SKY SMP private timer using CPU control registers rather than MMIO. Important symbols are the PTIM CSR names, per-CPU `struct timer_of csky_to`, `request_percpu_irq()`, CPU hotplug callbacks, and the simple `clocksource csky_clocksource`; it depends on C-SKY `mfcr/mtcr` register ops, `timer-of.h` for clock rate acquisition, and percpu IRQ support. Integration role: each CPU gets a private oneshot clockevent, while the same architectural counter register is used as the shared clocksource and sched_clock. Risks/study notes: DT provides clock/IRQ but not base addresses, rollback only cleans `timer_of` resources, and there is no MMIO abstraction to inspect hardware state from generic tooling.
