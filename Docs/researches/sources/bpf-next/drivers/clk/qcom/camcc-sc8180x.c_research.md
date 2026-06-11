# Research: sources/bpf-next/drivers/clk/qcom/camcc-sc8180x.c

Source group: `group-001120-b23012522205`
Grouped report: `Docs/researches/groups/group-001120-b23012522205_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sc8180x.c`
- Purpose: Qualcomm SC8180X camera clock-controller driver with a larger topology than SC7280: BPS, four CCI blocks, four IFE blocks, four IFE-lite blocks, two IPE blocks, FD core, ICP, LRME, JPEG, CSI/CSIPHY, and MCLK0-7.
- Important symbols/config: PLLs use mixed hardware types: `TRION` (`cam_cc_pll0/1/3/4/5/6`) and `REGERA` (`cam_cc_pll2`). `cam_cc_sc8180x_clocks[]`, `cam_cc_sc8180x_gdscs[]`, and `cam_cc_sc8180x_resets[]` are the main exported registries. `cam_cc_sc8180x_driver_data` adds `alpha_plls[]` and `clk_cbcrs[]`, so common probe code can initialize PLLs and force critical CBCRs on.
- Dependencies: depends on DT binding IDs from `qcom,sc8180x-camcc.h`, common QCOM clock helpers, and the reset framework. Parent references use DT indices (`DT_BI_TCXO`, etc.) rather than firmware-name strings, which shifts more of the parent contract into binding/index order.
- Integration role: `cam_cc_sc8180x_desc` enables a richer generic path than SC7280: it includes clocks, resets, GDSCs, `use_rpm = true`, and driver data for PLL/critical-clock handling. Probe is minimal: `cam_cc_sc8180x_probe()` just calls `qcom_cc_probe()`.
- Risks / sharp edges: not every logical parent enum has a separately exported/output-modeled clock. For example, several `*_OUT_EVEN` parent slots are satisfied by raw PLL `hw` objects rather than dedicated post-divider objects, so naming can overstate what is explicitly modeled. `cam_cc_pll2_out_main` uses `REGERA` registers but the visible postdiv ops pointer is `clk_alpha_pll_postdiv_trion_ops`, which is likely intentional sharing but is a detail worth checking when studying PLL support. Critical always-on clocks are carried as raw CBCR addresses (`0xc1e4`, `0xc200`) rather than normal clock objects in the visible table.
- Study notes: this file shows the newer “descriptor-driven” CAMCC style: resets are first-class, runtime/critical-clock policy is pushed into `qcom_cc_desc`/`driver_data`, and the probe body stays thin. It is a useful contrast with SC7280 for understanding how newer QCOM CC drivers centralize setup in common helpers.
