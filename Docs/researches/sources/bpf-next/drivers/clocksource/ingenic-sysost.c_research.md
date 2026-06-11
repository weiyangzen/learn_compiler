# Research: sources/bpf-next/drivers/clocksource/ingenic-sysost.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/ingenic-sysost.c`
- Purpose: early timer driver for Ingenic XBurst SYSOST, exposing two derived clocks from the OST block plus a per-CPU one-shot clockevent and a 32-bit free-running clocksource/sched_clock.
- Important symbols: `struct ingenic_ost`, `struct ingenic_ost_clk`, `ingenic_ost_probe()`, `ingenic_ost_global_timer_init()`, `ingenic_ost_percpu_timer_init()`, `ingenic_ost_cevt_set_next()`, `ingenic_ost_global_timer_read_cntl()`. Clock divider control comes from `OSTCCR_PRESCALE1_MASK`/`OSTCCR_PRESCALE2_MASK`; channel enables use `OSTESR_*`/`OSTECR_*`.
- Dependencies/configuration: relies on OF timer declaration (`TIMER_OF_DECLARE`), OF clock provider registration, IRQ 0 for the per-CPU timer, and `dt-bindings/clock/ingenic,sysost.h` channel IDs. Uses a single `"ost"` parent clock plus exported child clocks `"percpu timer"` and `"global timer"`.
- Integration role: `ingenic_ost_probe()` maps MMIO, enables the OST block clock, registers two clock-provider outputs, then `ingenic_ost_init()` wires channel 2 as clocksource and channel 1 as clockevent before registering `sched_clock`.
- Risks: global singleton `ingenic_ost` means one active instance; cleanup is asymmetric after init failures; `of_irq_get()` checks `!timer_virq` rather than `< 0`; the clocksource only reads `OST2CNTL`, so visible width is 32-bit.
- Study notes: rate selection is discrete (`/1`, `/4`, `/16`) via `ingenic_ost_get_prescale()`. Clockevent programming clears flags, reloads `OST1DFR`, clears channel 1, enables it, then unmasks compare interrupt.
