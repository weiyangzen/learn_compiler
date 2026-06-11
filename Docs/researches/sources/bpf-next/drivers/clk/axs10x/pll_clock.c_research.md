# Research: sources/bpf-next/drivers/clk/axs10x/pll_clock.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/axs10x/pll_clock.c`
Purpose: generic AXS10X PLL driver for ARC/PGU style PLLs, supporting both early `CLK_OF_DECLARE` setup and normal platform probing. Important symbols: extensive register field macros, config tables `arc_pll_cfg` and `pgu_pll_cfg`, divider helpers `axs10x_div_get_value()` / `axs10x_encode_div()`, and `axs10x_pll_ops`. Dependencies: MMIO for divider and lock/error registers, OF match data for PGU clocks, and common clock registration/provider APIs. Integration/risk/study notes: `set_rate` waits `PLL_MAX_LOCK_TIME` and checks `PLL_LOCK`/`PLL_ERROR`, making this driver more defensive than the I2S variant; ARC early-init always uses `arc_pll_cfg`, while platform-probed PGU instances depend on `of_device_get_match_data()`.
