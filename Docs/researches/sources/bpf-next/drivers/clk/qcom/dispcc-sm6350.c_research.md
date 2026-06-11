# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm6350.c

Source group: `group-001127-de4f144b5e32`
Grouped report: `Docs/researches/groups/group-001127-de4f144b5e32_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm6350.c`
- Purpose: SM6350 display clock controller with one Fabia PLL, DP and DSI support, read-only dividers for hardware-governed link/byte interfaces, one GDSC, two resets, and critical sleep/XO branches.
- Important symbols/configuration: `disp_cc_pll0_config` programs the Fabia PLL; `disp_cc_mdss_byte0_div_clk_src` and `disp_cc_mdss_dp_link_div_clk_src` use `clk_regmap_div_ro_ops`, signaling hardware-owned divider state; `mdss_gdsc` enables `RETAIN_FF_ENABLE`.
- Dependencies: parent sources include DP PHY link/vco clocks, DSI PHY byte/dsi clocks, `gcc_disp_gpll0_clk`, and `bi_tcxo`; uses `clk_fabia_pll_configure` plus the standard Qualcomm CC registration path.
- Integration role: exposes a DP-capable MDSS clock tree for SM6350, including RSCC branches and separate sleep/XO branches needed by always-on display support.
- Risks and study notes: `disp_cc_parent_data_3` uses the same PLL hardware object for both “main” and “even” selector slots, so mux selector meaning depends on PLL framework behavior rather than distinct child clock objects; the presence of read-only dividers implies some interface rates are sampled from hardware reset/runtime state, not authored solely by Linux.
