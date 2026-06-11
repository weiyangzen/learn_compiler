# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm8550.c

Source group: `group-001153-4c147383d0b4`
Grouped report: `Docs/researches/groups/group-001153-4c147383d0b4_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sm8550.c`
- Purpose: Qualcomm GCC driver for SM8550. It declares the clock tree, reset lines, and GDSCs for major subsystems, then exposes them through the common QCOM clock-controller probe path.
- Important symbols/configuration:
  - Root PLLs: `gcc_gpll0`, `gcc_gpll4`, `gcc_gpll7`, `gcc_gpll9`, plus `gcc_gpll0_out_even` post-divider.
  - Parent selection is encoded through `gcc_parent_map_*` and `gcc_parent_data_*`; many RCGs reuse the same maps.
  - Rate generators: `clk_rcg2` instances for GP clocks, PCIe aux/phy-reconfig, PDM, many QUPV3 I2C/UART wrapper clocks, SDCC, UFS, USB.
  - Branch gates: large set of `clk_branch` nodes for bus/peripheral consumers; these are the leaf clocks registered in `gcc_sm8550_clocks[]`.
  - Power/reset: `gcc_sm8550_resets[]`, `gcc_sm8550_gdscs[]`, `gcc_dfs_clocks[]`, and `gcc_sm8550_desc`.
  - Probe quirks: registers DFS clocks, forces UFS ICE-core memory on via `regmap_update_bits()`, marks several camera/display/GPU/video clocks always-on, and clears sleep-vote register `0x52024`.
- Dependencies:
  - Linux common clock framework and Qualcomm helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `gdsc.h`, `reset.h`.
  - DT ABI comes from `dt-bindings/clock/qcom,sm8550-gcc.h`; clock array indices must match those IDs.
  - Runtime integration depends on `qcom_cc_map()`, `qcom_cc_register_rcg_dfs()`, `qcom_cc_really_probe()`, `qcom_branch_set_clk_en()`, and regmap I/O.
- Integration role: this file is mostly declarative data describing SM8550 GCC register layout. The final arrays/descriptors are the contract consumed by the generic Qualcomm clock controller core.
- Risks:
  - Extremely offset-heavy; wrong register or bit definitions silently misclock hardware.
  - Large repetition across QUPV3 and branch clocks makes copy/paste mistakes likely.
  - Several critical behaviors are hard-coded in probe with raw addresses rather than named symbols.
  - Fractional `F(...)` entries and mixed parent maps require careful review against hardware tables.
- Study notes:
  - Read it in layers: PLL roots -> parent maps -> `clk_rcg2` sources -> branch gates -> registration arrays -> probe.
  - QUPV3 wrapper clocks dominate the file and are also the DFS-managed clocks.
  - PCIe/UFS/USB paths show the standard Qualcomm pattern of source clock + branch gate + GDSC + reset block.
