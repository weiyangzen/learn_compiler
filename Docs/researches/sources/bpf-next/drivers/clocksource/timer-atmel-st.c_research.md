# Research: sources/bpf-next/drivers/clocksource/timer-atmel-st.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-atmel-st.c`
- Purpose: AT91 system-timer driver using the 32 kHz slow-clock counter as both clocksource and periodic/oneshot clockevent source.
- Important symbols: `read_CRTR()`, `at91rm9200_timer_interrupt()`, `clkevt32k_set_oneshot()`, `clkevt32k_set_periodic()`, `clkevt32k_next_event()`, `atmel_st_timer_init()`.
- Dependencies/configuration: syscon/regmap access to the ST block, one shared IRQ, and a slow clock from DT. The counter width is fixed at 20 bits (`AT91_ST_CRTV`/`AT91_ST_ALMV` implied by headers).
- Integration role: init disables and flushes all timer interrupts, requests the shared IRQ, enables the slow clock, sets `RTMR` prescaler to 1, then registers both the clockevent and a 32 kHz clocksource.
- Risks: `CRTR` is documented as asynchronously updated and potentially non-monotonic, hence the double-read stabilization loop; oneshot mode is implemented through an absolute alarm register and relies on a minimum delta of 2 ticks to avoid wrap races.
- Study notes: periodic handling compensates delayed ticks by looping while `crtr - last_crtr >= timer_latch`. Alarm and periodic interrupts share the same handler and are discriminated by status bits.
