# Research: sources/bpf-next/drivers/clocksource/nomadik-mtu.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/nomadik-mtu.c`
- Purpose: Nomadik/UX500 Multi-Timer Unit driver providing a 32-bit down-counting clocksource on timer 0 and a periodic/oneshot clockevent on timer 1.
- Important symbols: `read_CRTR()`, `nmdk_clkevt_next()`, `nmdk_clksrc_reset()`, `nmdk_clkevt_reset()`, `nmdk_timer_interrupt()`, `nmdk_timer_init()`.
- Dependencies/configuration: uses two named clocks (`apb_pclk`, `timclk`), OF MMIO + IRQ, and `clocksource_mmio_init(...readl_down)`. Also registers a `delay_timer`.
- Integration role: init enables clocks, chooses a prescaler (`/1` or `/16`) based on source frequency, programs timer 0 as continuous clocksource, then installs timer 1 as the kernel event source.
- Risks: shared globals (`mtu_base`, `clk_prescale`, `nmdk_cycle`) make this effectively singleton-only; periodic and oneshot behavior share state through `clkevt_periodic`; `nmdk_clkevt_next()` ignores its `ev` parameter.
- Study notes: `last_crtr`-style accumulation is not needed here because the clocksource is a plain 32-bit free-running counter. The minimum clockevent delta is raised when the rate is low.
