# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6795-pericfg.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-pericfg.c`
- Purpose: MT6795 peripheral clock driver handling UART per-port muxes, peripheral gates, and simple reset lines.
- Important symbols/config: `peri_clks[]` gives four UART source muxes; `peri_gates[]` covers USB, PWM, MSDC, UART/I2C/SPI, IRDA, DMA; `clk_rst_desc` maps a small reset set.
- Dependencies/integration: Uses `mt6795_peri_clk_lock` for composite registration; probe sequence is reset controller, gates, composites, OF provider.
- Risks: Peripheral gates often use `"axi_sel"` as parent even when functional data rate is controlled elsewhere; this can obscure true performance dependencies. Reset map is very small and easy to misread as exhaustive when it is not.
- Study notes: This file separates functional path selection (`uart*_ck_sel`) from simple bus gating, which is a recurring MTK pattern.
