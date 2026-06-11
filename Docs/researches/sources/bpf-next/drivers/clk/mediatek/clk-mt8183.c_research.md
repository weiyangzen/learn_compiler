# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183.c`
Purpose: the main MT8183 clock topology file, covering topckgen, infracfg, mcucfg, and pericfg-style minimal gates. Important symbols/config: `top_fixed_clks`/`top_divs` construct the primary derived clock namespace; `top_muxes` program `CLK_CFG_0..10` with several critical clocks (`axi_sel`, `sspm_sel`, `spm_sel`); `top_aud_comp` adds APLL I2S mux/divider chains; `mcu_muxes` expose CPU/bus source selects; `infra_clks` is a large AO-like gate set with reset support; `clk_mt8183_reg_mfg_mux_notifier()` installs a notifier so MFG can safely bypass to 26 MHz during parent changes. Dependencies/integration: depends on apmixed PLL providers and common MTK mux/gate/reset helpers; `of_match_clk_mt8183` dispatches to four descriptors by compatible. Risks/study notes: notifier-backed MFG mux handling is the most nontrivial logic here; many infra clocks are marked critical because they feed SSPM or security blocks, so accidental gating would be high impact.
