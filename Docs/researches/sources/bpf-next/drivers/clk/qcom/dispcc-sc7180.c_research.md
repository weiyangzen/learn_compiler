# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sc7180.c

Source group: `group-001126-cd29d9146864`
Grouped report: `Docs/researches/groups/group-001126-cd29d9146864_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sc7180.c`
- Purpose: SC7180 DISP_CC driver with one FABIA PLL, one exposed post-divider output, and a mixed DSI/DP display clock tree.
- Important symbols/configuration: `disp_cc_pll0` plus `disp_cc_pll0_out_even`; RCGs cover `mdss_ahb`, `byte0`, `dp_{aux,crypto,link,pixel}`, `esc0`, `mdp`, `pclk0`, `rot`, and `vsync`; probe builds a temporary `alpha_pll_config` for a 1380 MHz PLL setup and applies it via `clk_fabia_pll_configure()`.
- Dependencies/integration: integrates through `qcom_cc_map()` and `qcom_cc_really_probe()` rather than `qcom_cc_probe()`; uses DT-parent `fw_name` bindings from `qcom,dispcc-sc7180.h`; exposes one GDSC and two resets.
- Risks: the “out_even” post-divider name is hardware terminology, not an obvious divide-by-2 guarantee in this file alone, since the divider table only exposes `{0x0, 1}`; branch halt modes mix `BRANCH_HALT`, `BRANCH_VOTED`, and divider ops variants, so power/enable behavior is not uniform across branches.
- Study notes: this is a clean example of manual PLL bring-up with a derived post-divider clock later reused as an RCG parent.
