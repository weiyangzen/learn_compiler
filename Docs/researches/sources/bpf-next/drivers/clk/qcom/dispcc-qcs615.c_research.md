# Research: sources/bpf-next/drivers/clk/qcom/dispcc-qcs615.c

Source group: `group-001126-cd29d9146864`
Grouped report: `Docs/researches/groups/group-001126-cd29d9146864_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-qcs615.c`
- Purpose: DISP_CC driver for QCS615 with one PLL, one DP path, DSI byte/pixel support, rotation clocks, and RSCC clocks.
- Important symbols/configuration: `disp_cc_pll0` uses default alpha PLL registers with `clk_alpha_pll_slew_ops`; parent maps cover TCXO, GPLL0, one DP PHY link/div clock, and two DSI DSICLK sources; notable RCGs are `mdss_dp_{aux,crypto,link,pixel,pixel1}`, `mdss_mdp`, `mdss_rot`, `mdss_pclk0`, `mdss_vsync`, and `mdss_byte0`; the only critical CBCR listed is XO at `0x6054`.
- Dependencies/integration: uses `qcom_cc_probe()` with `driver_data` to register the PLL list and critical clocks; integrates with one `mdss_core_gdsc`; no reset table is declared in the visible file.
- Risks: many clocks derive from external PHY outputs, so successful runtime use depends on those providers and their DT wiring being correct; several frequency tables reuse the same parent selector and divider fields across different nominal rates, so rate interpretation should be confirmed against common-clock helper behavior.
- Study notes: this file shows a mid-generation pattern: descriptor-driven probe like the newer drivers, but simpler than Kaanapali and without extra sleep-source or register-configuration callbacks.
