# Research: sources/bpf-next/drivers/spi/spi-sun6i.c

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-sun6i.c`
- Purpose: Allwinner SPI master driver for several controller variants (`sun6i-a31`, `sun8i-h3`, `sun50i-r329`, `sun55i-a523`) with FIFO, interrupt, DMA, clock, reset, and runtime-PM support.
- Important symbols: `struct sun6i_spi_cfg` carries per-SoC differences (`fifo_depth`, `has_clk_ctl`, extra `mode_bits`); `struct sun6i_spi` stores controller state, DMA addresses, completions, and active buffers. Core flow is `sun6i_spi_transfer_one()`, with FIFO helpers `sun6i_spi_fill_fifo()` / `sun6i_spi_drain_fifo()` and IRQ handler `sun6i_spi_handler()`.
- Configuration details: register programming splits between global enable (`SUN6I_GBL_CTL_*`), transfer mode/CS (`SUN6I_TFR_CTL_*`), FIFO thresholds/reset, optional clock divider register (`SUN6I_CLK_CTL_REG`), and burst/xmit counters. Max transfer is `0xffffff - 1`.
- Dependencies/integration: plugs into `spi_controller` with `set_cs`, `transfer_one`, `max_transfer_size`, runtime PM, optional DMA channels `tx`/`rx`, device tree match data, clock/reset framework, and completion-based IRQ/DMA synchronization.
- Risks: DMA is enabled only when both DMA channels exist and transfer length exceeds FIFO depth, so capability is all-or-nothing. Timeout/error cleanup terminates DMA but otherwise largely relies on controller reset/FIFO reset per transfer. Dual/quad support is only exposed for R329/A523 configs via `mode_bits`.
- Study notes: good example of Linux SPI controller structure with a clean split between PIO and DMA paths, plus per-SoC clocking differences (`has_clk_ctl` vs sample-delay mode selection).
