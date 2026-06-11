# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm6115.c

Source group: `group-001127-de4f144b5e32`
Grouped report: `Docs/researches/groups/group-001127-de4f144b5e32_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm6115.c`
- Purpose: SM6115 display clock controller built around one default alpha PLL plus an exported post-divider clock (`disp_cc_pll0_out_main`), DSI display paths, sleep clocking, one GDSC, and one reset.
- Important symbols/configuration: `disp_cc_pll0_config` programs a 768 MHz PLL; `disp_cc_pll0_out_main` is a separate `clk_alpha_pll_postdiv`; byte and pixel source clocks carry `CLK_OPS_PARENT_ENABLE | CLK_GET_RATE_NOCACHE` because the comments state parent clocks must be enabled for `set_rate`/`set_parent`.
- Dependencies: external parents are `bi_tcxo`, `sleep_clk`, DSI PHY byte/dsi clocks, and `DT_GPLL0_DISP_DIV`; generic helpers are `clk_alpha_pll_configure`, `qcom_branch_set_clk_en`, `qcom_cc_map`, and `qcom_cc_really_probe`.
- Integration role: provides the MDSS AHB/MDP/ROT/PCLK/BYTE/VSYNC/SLEEP topology for SM6115 and exposes both PLL and postdiv outputs to DT consumers via `disp_cc_sm6115_clocks`.
- Risks and study notes: probe hard-enables register `0x604c` as “`DISP_CC_XO_CLK`”, but this file does not model a corresponding exported XO branch clock object, so some always-on behavior is out-of-band; `disp_cc_mdss_byte0_intf_clk` is fed from the divider source while `disp_cc_mdss_byte0_clk` and `disp_cc_mdss_pclk0_clk` require uncached rate reads, which is a hint that real hardware rate state matters more than the static tables.
