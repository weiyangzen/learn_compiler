# Research: sources/bpf-next/drivers/dma/lpc32xx-dmamux.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/lpc32xx-dmamux.c`
- Purpose: DMA router for LPC32xx, selecting between alternate request-signal sources by toggling syscon bits and then forwarding to a DMA master.
- Important symbols/configuration: static mux table `lpc32xx_muxes[]` with signal numbers and control bits; reserve/release hooks `lpc32xx_dmamux_reserve` and `lpc32xx_dmamux_release`; syscon register offsets `LPC32XX_SSP_CLK_CTRL` and `LPC32XX_I2S_CLK_CTRL`.
- Dependencies/integration/risk/study notes: depends on parent syscon regmap and OF DMA router registration; integrates by validating a 3-cell request, programming one mux bit, then reducing args for the master DMA; visible risk is mostly diagnostic quality, with debug/error messages using `name_sel1` in both ternary branches so routed-source reporting is misleading.
