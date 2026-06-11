# Research: sources/bpf-next/drivers/clk/qcom/camcc-sm8150.c

Source group: `group-001121-7578746c3b04`
Grouped report: `Docs/researches/groups/group-001121-7578746c3b04_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sm8150.c`
- Purpose: SM8150 camera clock controller with runtime PM, reset support, Trion/Regera PLLs, multiple IFE-lite paths, and always-on GDSC support during probe.
- Important symbols/configuration: Trion PLL0/1/3/4 with even/odd postdiv outputs; Regera PLL2 with `cam_cc_pll2_out_main`; parent maps emphasize shared camera performance roots (`PLL0` odd/even/main, `PLL2` main, `PLL3/4` even); resets are exposed in `cam_cc_sm8150_resets[]`; GDSCs cover `titan_top`, `bps`, `ife_0/1`, and `ipe_0/1`.
- Dependencies/integration: adds `pm_runtime` to the usual Qualcomm CAMCC stack; `probe()` enables runtime PM, resumes the device, maps registers, configures PLLs, forces `cam_cc_gdsc_clk` on via `qcom_branch_set_clk_en(regmap, 0xc1e4)`, then calls `qcom_cc_really_probe()`.
- Risks/quirks visible here: runtime-PM ordering matters because register access happens only after `pm_runtime_resume_and_get()`; there is no separate exported `PLL2_OUT_EARLY` clock object, so the “early” parent used by MCLKs is modeled indirectly through `cam_cc_pll2.clkr.hw`; both IFE-lite CSID RCGs reuse `ftbl_cam_cc_fd_core_clk_src`, so CSID rates are coupled to a table named for another block.
- Study notes: compared with the older files, this one is the clearest example of CAMCC as a power-managed device rather than a static clock block; the descriptor also demonstrates the combined use of clocks, resets, and GDSCs without a separate `clk_hws[]` export table.
