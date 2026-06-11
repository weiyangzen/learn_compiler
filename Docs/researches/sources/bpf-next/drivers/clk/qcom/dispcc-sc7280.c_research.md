# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sc7280.c

Source group: `group-001126-cd29d9146864`
Grouped report: `Docs/researches/groups/group-001126-cd29d9146864_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sc7280.c`
- Purpose: SC7280 DISP_CC driver extending the SC7180-style design with both DP and eDP clock paths plus a standalone sleep branch.
- Important symbols/configuration: one `LUCID` PLL (`disp_cc_pll0`) configured in probe; RCGs exist for `mdss_dp_*`, `mdss_edp_*`, `mdss_ahb`, `byte0`, `esc0`, `mdp`, `pclk0`, `rot`, and `vsync`; dividers include DP and eDP link dividers plus byte0 divider; probe keeps the XO branch alive via `qcom_branch_set_clk_en(regmap, 0x5008)`.
- Dependencies/integration: uses the manual `qcom_cc_map()`/`clk_lucid_pll_configure()`/`qcom_cc_really_probe()` flow; integrates one GDSC and two resets through `qcom,dispcc-sc7280.h`.
- Risks: the registered sleep clock is a branch without a visible source clock object, so not every hardware clock source is modeled symmetrically; GPLL parent names differ slightly from some other files (`gcc_disp_gpll0_clk`), which makes DT/provider-name matching important.
- Study notes: compared with SC7180, the key architectural expansion is parallel DP and eDP pipelines while retaining the same manual probe style and XO keepalive pattern.
