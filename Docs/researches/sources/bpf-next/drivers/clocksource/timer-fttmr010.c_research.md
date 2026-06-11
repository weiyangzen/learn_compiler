# Research: sources/bpf-next/drivers/clocksource/timer-fttmr010.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-fttmr010.c`
- Purpose: Faraday/Gemini/Moxart/ASPEED timer driver using timer 2 as free-running clocksource/sched_clock and timer 1 as periodic/oneshot clockevent.
- Important symbols: `struct fttmr010`, `fttmr010_timer_set_next_event()`, `fttmr010_timer_set_periodic()`, `fttmr010_timer_shutdown()`, `ast2600_timer_shutdown()`, `fttmr010_common_init()`.
- Dependencies/configuration: OF clock `"PCLK"`, MMIO, one IRQ, and SoC-specific control-register layouts for classic vs ASPEED vs AST2600 variants. Registers for interrupt state/mask exist only on non-ASPEED variants.
- Integration role: common init maps the block, selects the right timer-1 enable bits, starts timer 2 as a free-running clocksource, registers sched_clock and a `clocksource_mmio`, then attaches timer 1 as the event source.
- Risks: count direction differs by variant; ASPEED uses down-counting and different enable bits, while non-ASPEED uses count-up plus match/overflow interrupts. AST2600 has a special clear register and separate IRQ-ack path.
- Study notes: `local_fttmr` is a fast singleton for sched_clock/delay reads. The clocksource read helper choice (`readl_up` vs `readl_down`) is selected at init based on variant behavior.
