# Research: sources/bpf-next/drivers/clocksource/timer-imx-sysctr.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-imx-sysctr.c`
Wraps the NXP i.MX system counter as a `timer_of`-based one-shot clockevent driver, with private per-SoC counter high/low offsets. Key items are `struct sysctr_private`, `sysctr_read_counter()`, `sysctr_set_next_event()`, `__sysctr_timer_init()`, and the two `TIMER_OF_DECLARE()` entries for standard and i.MX95 layouts; it depends on `timer-of.h` and shared clock/IRQ/base acquisition. Integration is clockevent-only: compare registers are programmed against the free-running counter, and the driver optionally divides the source clock unless `nxp,no-divider` is present. Risks/study notes: global static `to_sysctr` means single-instance semantics, compare-high masking to 20 bits is hardware-specific and worth validating, and no clocksource/sched_clock is provided here.
