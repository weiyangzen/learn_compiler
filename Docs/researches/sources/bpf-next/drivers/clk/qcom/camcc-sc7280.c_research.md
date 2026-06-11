# Research: sources/bpf-next/drivers/clk/qcom/camcc-sc7280.c

Source group: `group-001120-b23012522205`
Grouped report: `Docs/researches/groups/group-001120-b23012522205_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sc7280.c`
- Purpose: Qualcomm SC7280 camera clock-controller driver. It models the CAM_CC clock tree, power domains, and DT-visible clock IDs for camera blocks such as BPS, IFE0/1/2, IFE-lite0/1, IPE0, ICP, JPEG, LRME, CSI timers, CSIPHY, and MCLK0-5.
- Important symbols/config: `cam_cc_pll0..6` define the top-level PLLs, mostly `LUCID` plus one `ZONDA` (`cam_cc_pll2`). Output post-dividers (`*_out_even`, `*_out_odd`, `*_out_aux*`) feed `clk_rcg2` sources such as `cam_cc_bps_clk_src`, `cam_cc_camnoc_axi_clk_src`, `cam_cc_ife_*_clk_src`, and `cam_cc_mclk*_clk_src`. `cam_cc_sc7280_clocks[]` is the exported clock-ID map, `cam_cc_sc7280_gdscs[]` holds power domains, and `cam_cc_sc7280_desc` is the registration descriptor.
- Dependencies: uses the common Qualcomm clock framework (`common.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `gdsc.h`) plus DT binding IDs from `qcom,camcc-sc7280.h`. Parent inputs come from firmware names (`bi_tcxo`, `bi_tcxo_ao`, `sleep_clk`), so DT wiring is part of the integration contract.
- Integration role: `cam_cc_sc7280_probe()` maps the register space with `qcom_cc_map()`, explicitly programs each PLL via `clk_lucid_pll_configure()` / `clk_zonda_pll_configure()`, then hands the whole description to `qcom_cc_really_probe()`. This is a “manual PLL setup + generic registration” pattern.
- Risks / sharp edges: the file is heavily table-driven and offset-based, so mistakes in register offsets, mux parent maps, or reused frequency tables would be hard to detect at compile time. Several rate tables use fractional divisors (`1.5`, `7.5`), which makes correctness depend on the `F(...)` macro semantics. `cam_cc_gdsc_clk` is marked `CLK_IS_CRITICAL`, so behavior around always-on clocks is partly encoded here rather than only in runtime policy.
- Study notes: the structure repeats a clear pattern: PLL definition -> parent maps/data -> source RCGs -> leaf branches -> GDSCs -> ID arrays -> probe. This file is a good reference for older-style QCOM CC drivers that still configure PLLs directly in the probe path and do not expose an explicit reset map in the visible descriptor.
