# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm8750.c

Source group: `group-001128-e8829533cf85`
Grouped report: `Docs/researches/groups/group-001128-e8829533cf85_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm8750.c`
- Purpose: DISP_CC driver for `qcom,sm8750-dispcc`; compared with SM8550-family code it adds a third PLL, `esync` clocks, an `osc` clock, and a third pixel clock source.
- Important symbols/config: `disp_cc_pll0`/`pll1` are Taycan ELU PLLs sourced from `DT_BI_TCXO`; `disp_cc_pll2` is a Pongo ELU PLL sourced from `DT_SLEEP_CLK`; parent maps `4` and `10` route `PLL2` into `esync`/`osc`; `ftbl_disp_cc_mdss_mdp_clk_src` reaches `575000000`; `disp_cc_mdss_mdp_clk` uses `clk_branch2_aon_ops`.
- Dependencies: same Qualcomm clock-controller stack and DT bindings from `qcom,sm8750-dispcc.h`; `probe` relies on PM runtime, regmap-backed register access, and the PLL-specific configure helpers `clk_taycan_elu_pll_configure` / `clk_pongo_elu_pll_configure`.
- Integration role: registers the SM8750 display clock controller, then explicitly turns on hardware clock gating for MDP and forces several always-on branches by raw register offset: sleep, XO, RSCC AHB, and RSCC VSYNC.
- Risks/study notes: the comment above `disp_cc_mdss_mdp_clk_src` says downstream may use a separate hardware voter named `cesta`, so upstream manual control might not model production behavior exactly. `disp_cc_sm8750_regmap_config.max_register` deliberately stops below TrustZone-owned space near `0x10000`, so future register additions in that range need special handling. RSCC clocks are force-enabled in `probe` but are not represented as branch clock objects in the visible clock table.
