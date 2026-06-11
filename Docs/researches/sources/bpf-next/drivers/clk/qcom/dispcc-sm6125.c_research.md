# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm6125.c

Source group: `group-001127-de4f144b5e32`
Grouped report: `Docs/researches/groups/group-001127-de4f144b5e32_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm6125.c`
- Purpose: SM6125 DISP_CC driver with one alpha PLL, DSI plus DP display paths, one GDSC, one reset, and a critical XO branch.
- Important symbols/configuration: `disp_cc_pll0` has `SUPPORTS_DYNAMIC_UPDATE`; `ftbl_disp_cc_mdss_dp_crypto_clk_src` and `ftbl_disp_cc_mdss_dp_link_clk_src` add DP PHY-derived rates; `disp_cc_xo_clk` is a branch marked `CLK_IS_CRITICAL`, unlike the hardcoded always-on write pattern used by some other files.
- Dependencies: DT parents are named by firmware strings (`bi_tcxo`, `dp_phy_pll_*`, DSI PHY outputs, `gcc_disp_gpll0_div_clk_src`); uses `clk_alpha_pll_configure`, `qcom_cc_map`, and `qcom_cc_really_probe`.
- Integration role: supplies both DSI and DP display clock plumbing for SM6125, including DP aux/link/pixel clocks and MDSS core/rot/pclk paths.
- Risks and study notes: `disp_cc_mdss_byte0_intf_clk` is wired directly to `disp_cc_mdss_byte0_clk_src` rather than a dedicated divider source, unlike nearby SoC implementations; voted branches use `BRANCH_VOTED` here instead of `BRANCH_HALT_VOTED`, so halt semantics are SoC-specific and should not be normalized blindly; the PLL supports dynamic updates, which matters if later code expects immutable PLL programming.
