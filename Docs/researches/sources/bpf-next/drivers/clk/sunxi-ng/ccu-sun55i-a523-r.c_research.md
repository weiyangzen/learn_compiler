# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun55i-a523-r.c

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun55i-a523-r.c`
PRCM/R-domain CCU for A523, providing small always-on/root clocks (`r-ahb`, `r-apb0`, `r-apb1`) and a narrow peripheral set: timers, TWD, PWM controller, R-SPI, spinlock, msgbox, UART/I2C, PPU, CPU BIST, IR RX, DMA, RTC, and CPUCFG. Important symbols are the parent-data arrays using firmware names and cross-CCU named parents (`pll-periph0-300M`, `pll-audio`), the onecell/reset tables, and the critical flags on `bus_r_dma_clk` and `bus_r_cpucfg_clk`. Integration is via `allwinner,sun55i-a523-r-ccu`; the main risk is that some parent wiring depends on globally registered clock names rather than local hardware handles, which makes cross-driver naming consistency part of the functional contract.
