# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8173-pericfg.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8173-pericfg.c`
Purpose: provides MT8173 peripheral gate clocks, per-UART source muxes, and simple reset-controller metadata. Important symbols/config: `peri0_cg_regs`/`peri1_cg_regs` define gate banks; `peri_clks[]` gives four `uart*_ck_sel` muxes; `peri_gates[]` covers NFI, PWMs, USB, DMA, MSDC, UART/I2C, SPI, AUXADC, IR, NFIECC; `clk_rst_desc` maps two reset banks. Dependencies/integration: bound through `mediatek,mt8173-pericfg` with `mtk_clk_simple_probe`; depends on top-level mux parents such as `usb20_sel`, `spi_sel`, `msdc30_*_sel`, `uart_sel`. Risks/study notes: reset support is integrated here, so pericfg consumers may depend on both clock and reset registration being correct.
