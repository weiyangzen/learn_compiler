# Research: sources/bpf-next/drivers/clk/qcom/gcc-qdu1000.c

Source group: `group-001143-1ee760ae50cc`
Grouped report: `Docs/researches/groups/group-001143-1ee760ae50cc_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-qdu1000.c`

- Purpose: Qualcomm GCC driver for QDU1000, again using the common clock framework plus Qualcomm reset/GDSC helpers. It registers the controller for `compatible = "qcom,qdu1000-gcc"`.
- Important symbols/configuration: the driver defines many fixed PLL roots (`gcc_gpll0` through `gcc_gpll8`), with even post-div outputs for `gpll0`, `gpll1`, `gpll2`, and `gpll5`. DT parent indices are simpler than QCS8300: TCXO, sleep clock, one PCIe pipe/aux input, and one USB3 wrapper pipe input.
- Clock topology: same general pattern as other Qualcomm GCC drivers: `parent_map`/`clk_parent_data` tables feed `clk_rcg2` source clocks, some PHY muxes (`gcc_pcie_0_pipe_clk_src`, `gcc_usb3_prim_phy_pipe_clk_src`), one post-divider for mock UTMI, and many `clk_branch` gates exported via `gcc_qdu1000_clocks[]`.
- Major functional areas visible here: eCPRI DMA/GSI clocks, PCIe0 clocks, GP clocks, QUPv3 wrapper 0/1 serial clocks, SDCC5 app/ICE clocks, SM bus clocks, TSC clocks, USB3 primary clocks, and several Ethernet/eCPRI/APB/debug interconnect branches.
- ABI/integration role: `gcc_qdu1000_clocks[]`, `gcc_qdu1000_gdscs[]`, and `gcc_qdu1000_resets[]` are the binding-facing object tables keyed by `dt-bindings/clock/qcom,qdu1000-gcc.h`. This file is effectively the implementation behind that exported clock/reset ID namespace.
- Power/reset dependencies: three GDSCs are exposed (`pcie_0_gdsc`, `pcie_0_phy_gdsc`, `usb30_prim_gdsc`). Reset mappings cover eCPRI blocks, Ethernet wrapper, PCIe core and PHY pieces, PDM, QUPV3 wrappers, SDCC5, TSC, USB30, and multiple USB PHY blocks.
- Probe behavior: `gcc_qdu1000_probe()` maps registers, sets `BIT(14)` at `0x9d024` to force memory core on for `gcc_pcie_0_mstr_axi_clk`, registers DFS for all QUPv3 wrapper source RCGs, then performs `qcom_cc_really_probe()`. Unlike QCS8300, the probe path is narrower and has no bulk always-on branch enables.
- Risks: the manual `regmap_update_bits(regmap, 0x9d024, BIT(14), BIT(14))` is a notable magic-register tweak with no symbolic wrapper, so hardware intent must be preserved by comment alone. As with any large GCC table, register offsets, array indices, and selected `halt_check` semantics are easy to desynchronize. QUPv3 definitions are highly repetitive, so review should focus on accidental deviations in `cmd_rcgr`, rate tables, or enable bits.
- Study notes: a good slice is PCIe0, because it shows all object types in one path: external PHY inputs -> `gcc_pcie_0_phy_aux_clk_src` / `gcc_pcie_0_pipe_clk_src` -> RCG/branch clocks -> GDSC and reset lines -> probe-time mem-core override. Another useful slice is the eCPRI cluster, which shows how non-peripheral fabric clocks are modeled with dedicated PLL branches plus AXI/AHB consumers.
