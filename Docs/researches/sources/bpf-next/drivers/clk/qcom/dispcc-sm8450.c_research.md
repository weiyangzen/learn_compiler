# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm8450.c

Source group: `group-001127-de4f144b5e32`
Grouped report: `Docs/researches/groups/group-001127-de4f144b5e32_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm8450.c`
- Purpose: SM8450/SM8475 display clock controller with dual PLLs, four DPTX blocks, dual DSI paths, split MDSS core domains (`mdss_gdsc`, `mdss_int2_gdsc`), extensive pixel/link/aux branches, runtime PM, and reset handling.
- Important symbols/configuration: `DISP_CC_MISC_CMD` is used for MDP clock-gating writes; SM8450 uses Lucid Evo reset PLL ops/configs, while SM8475 switches both PLL objects to Lucid OLE register layouts and init ops in probe; parent maps are indexed and sparse, matching the comment that DT-parent order is ABI-relevant.
- Dependencies: relies on runtime PM, DT-parent indices for TCXO/AO/sleep/DSI/DP PHY inputs, and multiple clock helper families (`clk_lucid_evo_pll_configure`, `clk_lucid_ole_pll_configure`, `qcom_branch_set_clk_en`, `qcom_cc_map`, `qcom_cc_really_probe`).
- Integration role: this is the SoC-specific register map for a very large modern display subsystem, including multiple DPTX lanes, duplicated MDP/ROT/VSYNC clocks for second internal display domains, and RSCC/reset control.
- Risks and study notes: probe mutates `disp_cc_pll0`/`disp_cc_pll1` objects in place for the SM8475 variant, so later code must not assume their `regs` or `hw.init` fields are immutable; some parent maps are intentionally non-linear and interleave DSI byte/dsi or DP link/vco selectors, so selector values must be treated as hardware ABI, not simplified; `disp_cc_mdss_dptx1_usb_router_link_intf_clk` takes `disp_cc_mdss_dptx0_link_div_clk_src` as its parent, which stands out as either intentional shared-router wiring or a copy/paste-sensitive spot worth verifying.
