# Research: sources/bpf-next/drivers/clk/qcom/gcc-kaanapali.c

Source group: `group-001135-fd89f5b754e1`
Grouped report: `Docs/researches/groups/group-001135-fd89f5b754e1_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-kaanapali.c`
Implements the Qualcomm Global Clock Controller driver for the `qcom,kaanapali-gcc` DT compatible. The file is a large static clock topology description: PLL roots (`gcc_gpll0/1/4/7/9` plus `gcc_gpll0_out_even`), parent maps/`clk_parent_data`, many `clk_rcg2` rate generators, `clk_branch` gates, a few PHY mux/divider helpers, GDSCs, reset mappings, and the final `qcom_cc_desc` used by `qcom_cc_probe()`.

Important visible structure:
- Input clock indices (`DT_*`) and logical parent IDs (`P_*`) separate DT-provided sources from internal mux selection values.
- Many subsystems are modeled explicitly: PCIe, UFS PHY, USB3, SDCC, PDM, GP clocks, and several QUPv3 wrapper instances. The pattern is usually `*_clk_src` RCG or mux feeding a `*_clk` branch.
- `gcc_kaanapali_clocks[]`, `gcc_kaanapali_gdscs[]`, and `gcc_kaanapali_resets[]` are the exported ABI surface keyed by dt-binding IDs from `qcom,kaanapali-gcc.h`.
- `gcc_dfs_clocks[]` enables DFS handling for a large set of QUPv3 serial source clocks.
- `clk_kaanapali_regs_configure()` applies one special hardware quirk: `qcom_branch_set_force_mem_core()` for `gcc_ufs_phy_ice_core_clk`.

Dependencies and integration role:
- Depends on the Qualcomm common clock framework helpers in `common.h`, `clk-*.h`, `gdsc.h`, and `reset.h`, plus the dt-binding header for public clock/reset IDs.
- Registers as a platform driver with `subsys_initcall`, exposing clocks/resets/power domains to consumers through the common Qualcomm CC probe path.

Risks and study notes:
- The file is highly table-driven and copy-paste heavy; correctness depends on exact register offsets, halt semantics, parent maps, and binding index alignment.
- There are many repeated frequency tables reused across wrappers; maintenance errors are most likely to appear as wrong `cmd_rcgr` offsets or mismatched source/branch pairing.
- `gcc_kaanapali_critical_cbcrs[]` contains two entries at `0x52010` with different comments, worth checking against hardware docs if debugging critical-clock bring-up.
- Good study path: follow one domain end-to-end, e.g. `gcc_usb30_prim_master_clk_src` -> `gcc_usb30_prim_master_clk` -> `gcc_kaanapali_clocks[]`, then compare with corresponding reset and GDSC entries.
