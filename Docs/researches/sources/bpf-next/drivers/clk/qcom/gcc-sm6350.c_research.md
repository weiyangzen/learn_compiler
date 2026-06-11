# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm6350.c

Source group: `group-001150-d4c9d6d64a06`
Grouped report: `Docs/researches/groups/group-001150-d4c9d6d64a06_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sm6350.c`
- Purpose: Qualcomm GCC driver for SM6350 that declares the SoC clock tree, reset lines, and a small set of power domains, then registers them with the common clock framework through `qcom_cc_really_probe()`.
- Important symbols/configuration: three root PLLs (`gpll0`, `gpll6`, `gpll7`), post-dividers (`gpll0_out_even`, `gpll0_out_odd`, `gpll6_out_even`), read-only dividers for GPU/NPU (`gcc_gpu_gpll0_main_div_clk_src`, `gcc_npu_pll0_main_div_clk_src`), many `clk_rcg2` rate generators, and many `clk_branch` gates. `gcc_sm6350_desc` is the central registration descriptor; `gcc_sm6350_regmap_config.max_register = 0xbf030`.
- Dependencies: Linux common clock/regmap APIs plus Qualcomm clock helpers from the included local headers; clock IDs come from `dt-bindings/clock/qcom,gcc-sm6350.h`, so array indices in `gcc_sm6350_clocks[]`, `gcc_sm6350_gdscs[]`, and `gcc_sm6350_resets[]` are ABI-facing.
- Integration role: wires major peripheral domains visible here: QUPV3 serial wrappers, SDCC1/2, UFS PHY, USB3 primary, PDM, GPU, NPU, camera/display/video interconnect clocks, and CPUSS/NOC plumbing. Branch clocks usually point back to an `*_clk_src` RCG and set `CLK_SET_RATE_PARENT` so consumer rate requests propagate upward.
- Probe behavior: maps the GCC register space, disables “GPLL0 active input” to NPU/GPU via raw `regmap_update_bits()` at `0x4cf00` and `0x45f00`, registers DFS support for the 12 QUPV3 serial RCGs, then finishes probe. This file uses `core_initcall()`, so it comes up relatively early.
- Power/reset model: exposes `usb30_prim_gdsc`, `ufs_phy_gdsc`, and two votable MMU/TBU GDSCs; reset map covers USB PHY, UFS PHY, SDCC1/2, and QUSB2 PHY blocks.
- Risks: this is a dense hand-written register table, so copy/paste mistakes in offsets, parent maps, or ID ordering would silently misroute clocks. Several “hw ctl” companion clocks share registers with normal branch gates, which is easy to misread during maintenance. No PLL programming is done here, so correct root PLL rates depend on firmware/bootloader state.
- Study notes: the reusable pattern is `parent_map` + `clk_parent_data` + `freq_tbl` + `clk_rcg2` + `clk_branch`. The QUPV3 and storage/USB tables are the most instructive examples of end-to-end clock source selection.
