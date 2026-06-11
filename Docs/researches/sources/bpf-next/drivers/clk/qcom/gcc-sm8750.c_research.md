# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm8750.c

Source group: `group-001154-084286675407`
Grouped report: `Docs/researches/groups/group-001154-084286675407_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sm8750.c`

This is the Qualcomm Global Clock Controller driver for the SM8750 SoC. It describes the GCC clock tree, reset lines, and power domains, then registers them through the common Qualcomm clock-controller framework when a `qcom,sm8750-gcc` platform device is probed.

- **Purpose**
  - Models SM8750 GCC PLLs, muxes, dividers, root clock generators, branch gates, GDSCs, and reset registers.
  - Exposes clock IDs defined by `dt-bindings/clock/qcom,sm8750-gcc.h` through the `gcc_sm8750_clocks[]` table.
  - Bridges DT-provided external inputs like `bi_tcxo`, `sleep_clk`, PCIe/UFS/USB PHY pipe/symbol clocks into the GCC topology.

- **Important symbols / configuration**
  - Input-parent enums: first enum defines DT input slots (`DT_BI_TCXO`, `DT_SLEEP_CLK`, PHY clocks); second enum defines logical parent IDs used by `parent_map` tables.
  - PLL roots: `gcc_gpll0`, `gcc_gpll1`, `gcc_gpll4`, `gcc_gpll7`, `gcc_gpll9`; `gcc_gpll0_out_even` is a post-divider output reused widely.
  - Parent selection tables: `gcc_parent_map_*` plus `gcc_parent_data_*` encode hardware mux values and source relationships.
  - Clock sources:
    - `clk_regmap_phy_mux`: PHY-fed sources such as `gcc_pcie_0_pipe_clk_src`.
    - `clk_regmap_mux`: symbol/pipe muxes for UFS and USB PHY-related clocks.
    - `clk_rcg2`: programmable rate generators for GP clocks, QUPV3 serial/QSPI clocks, SDCC, UFS PHY, USB, PCIe aux/rechange, etc.
    - `clk_regmap_div`: read-only post-dividers for `gcc_qupv3_wrap1_s2_clk_src` and USB mock UTMI.
  - Branch gates: many `clk_branch` instances expose consumer-facing clocks for PCIe, UFS, USB3, QUPV3, SDCC, video, camera, GPU, PDM, etc.
  - Power domains: `gcc_pcie_0_gdsc`, `gcc_pcie_0_phy_gdsc`, `gcc_ufs_mem_phy_gdsc`, `gcc_ufs_phy_gdsc`, `gcc_usb30_prim_gdsc`, `gcc_usb3_phy_gdsc`.
  - Reset provider: `gcc_sm8750_resets[]` maps block reset and some async reset bits to register offsets.
  - DFS registration: `gcc_dfs_clocks[]` marks selected QUPV3 RCGs for dynamic frequency scaling.
  - Regmap/QCOM descriptor: `gcc_sm8750_regmap_config` and `gcc_sm8750_desc` collect all provider metadata.

- **Dependencies**
  - Linux common clock framework headers and Qualcomm-specific clock helpers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, `reset.h`.
  - DT binding constants from `qcom,sm8750-gcc.h`.
  - Runtime helper APIs used in probe: `qcom_cc_map`, `qcom_cc_register_rcg_dfs`, `qcom_branch_set_clk_en`, `qcom_branch_set_force_mem_core`, `qcom_cc_really_probe`.

- **Integration role**
  - `gcc_sm8750_probe()` maps the MMIO/register space, registers DFS-capable RCGs, forces several branch clocks on via raw register writes, sets force-mem-core on two UFS clocks, then registers the clock/reset/power-domain provider.
  - `gcc_sm8750_match_table` binds this to `qcom,sm8750-gcc`.
  - `subsys_initcall(gcc_sm8750_init)` makes this available early enough for SoC bus/peripheral bring-up.

- **Risks / noteworthy details**
  - The file is heavily data-driven; correctness depends on exact register offsets, parent-map selector values, halt-check policies, and freq tables.
  - Probe contains hard-coded always-on register writes (`qcom_branch_set_clk_en` and `regmap_update_bits`) rather than symbolic clock objects for all affected clocks; that is harder to audit and easier to drift from hardware docs.
  - The comment `/* Check this frequency table.*/` on `ftbl_gcc_qupv3_wrap1_qspi_ref_clk_src` explicitly flags uncertainty.
  - Several clocks use `CLK_SET_RATE_PARENT`, so rate changes can propagate upward into shared PLL-derived sources.
  - `BRANCH_HALT_SKIP`, `BRANCH_HALT_DELAY`, and `VOTABLE`/`RETAIN_FF_ENABLE` GDSC flags imply hardware-specific behavior where incorrect settings could cause false halt detection or power sequencing issues.
  - The USB master source table uses fractional divisors (`4.5`, `2.5`) through the `F(...)` macro; this relies on Qualcomm clock macro semantics and is a good place to verify generated HID/M/N values.
  - Only one PCIe instance and selected peripheral blocks are visible here; consumers must use the exported IDs exactly as indexed in `gcc_sm8750_clocks[]`.

- **Study notes**
  - Read this file as layers: external inputs/PLLs -> parent maps -> RCG/div/mux sources -> branch clocks -> provider arrays -> probe.
  - For any given clock ID, the fastest path is:
    1. find it in `gcc_sm8750_clocks[]`,
    2. trace its `parent_hws` or `parent_data`,
    3. inspect the corresponding `freq_tbl`,
    4. note its enable register/halt register and any related GDSC/reset entry.
  - QUPV3 clocks dominate the DFS-capable set; PCIe/UFS/USB add the main PHY-facing integration complexity.
