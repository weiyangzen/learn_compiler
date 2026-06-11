# Research: sources/bpf-next/drivers/clocksource/timer-atmel-tcb.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-atmel-tcb.c`
- Purpose: AT91 TCB-based timer framework combining either one 32-bit channel or two chained 16-bit channels into a 32-bit clocksource, plus channel 2 as periodic/oneshot clockevent.
- Important symbols: `tc_get_cycles()`, `tc_get_cycles32()`, `tc_clksrc_suspend()/resume()`, `setup_clkevents()`, `tcb_setup_dual_chan()`, `tcb_setup_single_chan()`, `tcb_clksrc_init()`.
- Dependencies/configuration: depends on `soc/at91/atmel_tcb.h`, multiple named clocks (`t0_clk`, `t1_clk`, `t2_clk`, `slow_clk`), OF match data describing counter width and optional generic clock support, and syscore ops for suspend/resume of the free-running source.
- Integration role: DT init is guarded by singleton `tcaddr`; it picks a divisor giving at least ~5 MHz when possible, programs channel 0/1 as the clocksource, registers sched_clock and delay timer, then optionally programs channel 2 as clockevent.
- Risks: clocksource shape differs sharply between 16-bit and 32-bit TCB hardware; suspend/resume restores raw channel state from cached registers, so outside users of the same TCB block would be fragile. IRQ fallback from channel 2 to channel 0 reflects DT compatibility hazards.
- Study notes: dual-channel mode uses TIOA0 overflow to clock channel 1, yielding a 32-bit composite counter. Clockevent rate is slow-clock based on 16-bit hardware but derived from the selected divisor on 32-bit hardware.
