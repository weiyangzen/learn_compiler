# Research: sources/bpf-next/drivers/clocksource/timer-sp804.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-sp804.c`
Main SP804-family driver covering ARM SP804, Hisilicon 64-bit variants, and Integrator CP-specific handling. Important symbols are the two `sp804_timer` layout descriptors, `sp804_clocksource_and_sched_clock_init()`, `sp804_clockevents_init()`, `sp804_of_init()`, and the alternative `integrator_cp_of_init()` flow; dependencies include OF clocks/MMIO/IRQs, `timer-sp.h`, optional ARM delay registration, and shared static `sp804_clkevt[]`. Integration role: one hardware timer becomes clocksource/sched_clock/delay source and the other becomes the clockevent device, with variant-specific register layouts abstracted through descriptor structs. Risks/study notes: initialization is globally one-shot via `initialized`, `request_irq()` failure in `sp804_clockevents_init()` is only logged not returned, and the dual-role logic depends on DT property `arm,sp804-has-irq`.
