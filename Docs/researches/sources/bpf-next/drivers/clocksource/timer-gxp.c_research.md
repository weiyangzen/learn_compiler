# Research: sources/bpf-next/drivers/clocksource/timer-gxp.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-gxp.c`
Implements the HPE GXP timer as an early DT timer plus a later platform probe that spawns a child watchdog device. Key pieces are `struct gxp_timer`, `gxp_timer_init()`, `gxp_time_set_next_event()`, `gxp_timer_interrupt()`, register offsets/masks, `clocksource_mmio_init()`, and `sched_clock_register()`; it depends on OF clock/IRQ/MMIO helpers and `builtin_platform_driver()`. Integration is split: `TIMER_OF_DECLARE()` brings up the timer early, then the platform driver exposes shared registers to `"gxp-wdt"` via `platform_data`. Risks/study notes: duplicated `irq_of_parse_and_map()` call, hardcoded `TIMER0_FREQ` for clockevents while clocksource uses `clk_get_rate()`, global singleton state, and no obvious lifetime cleanup for the watchdog child path.
