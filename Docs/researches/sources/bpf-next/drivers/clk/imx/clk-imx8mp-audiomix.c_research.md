# Research: sources/bpf-next/drivers/clk/imx/clk-imx8mp-audiomix.c

Source group: `group-001104-c9ade6c2753b`
Grouped report: `Docs/researches/groups/group-001104-c9ade6c2753b_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8mp-audiomix.c`
- Purpose: driver for the i.MX8MP audio block controller, exposing its internal muxes/gates and dedicated SAI PLL as a separate clock provider.
- Important symbols/config: register offsets (`CLKEN0`, `SAI*_MCLK_SEL`, `SAI_PLL_*`); macro-generated selector table `sels[]` via `CLK_GATE`, `CLK_SAIn`, and `CLK_PDM`; `clk_imx8mp_audiomix_priv` stores MMIO base, suspend image, and onecell data; optional reset-controller registration is hidden behind `CONFIG_RESET_CONTROLLER`.
- Dependencies: `dt-bindings/clock/imx8mp-clock.h`, `clk.h`, runtime PM, auxiliary bus helpers, and PLL14xx support via `imx_dev_clk_hw_pll14xx()`.
- Integration role: runtime-enables the block before registering clocks, creates generic mux/gate clocks from `sels[]`, then explicitly builds the `sai_pll_ref_sel -> sai_pll -> sai_pll_bypass -> sai_pll_out -> sai_pll_out_div2` chain, exports the provider, and optionally spawns an auxiliary reset device if `#reset-cells` is present.
- Risks and study notes: the suspend/resume path blindly snapshots and restores all listed registers, so firmware-side updates would be lost; the generic registration loop relies on enum numbering matching CLKEN bank layout; `sai_pll_out_div2` is registered by name but not inserted into `clk_hw_data->hws[]`, which is fine for name-based parenting here but means no direct provider ID is visible in this file.
