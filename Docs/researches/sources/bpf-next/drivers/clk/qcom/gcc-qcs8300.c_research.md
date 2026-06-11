# Research: sources/bpf-next/drivers/clk/qcom/gcc-qcs8300.c

Source group: `group-001143-1ee760ae50cc`
Grouped report: `Docs/researches/groups/group-001143-1ee760ae50cc_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-qcs8300.c`

- Purpose: Qualcomm GCC driver for QCS8300. It models the SoC global clock controller as Linux common-clock objects plus reset lines and power domains, then registers them through `qcom_cc_*` helpers under `compatible = "qcom,qcs8300-gcc"`.
- Important symbols/configuration: external parent indices are split into DT-facing enums (`DT_BI_TCXO`, `DT_PCIE_*`, `DT_UFS_*`, `DT_USB3_*`) and internal parent IDs (`P_*`). Core roots are `gcc_gpll0/1/4/7/9`, with `gcc_gpll0_out_even` post-div output reused broadly.
- Clock topology: the file is mostly a declarative graph of `parent_map`/`clk_parent_data` tables, `clk_rcg2` sources with `freq_tbl` rate plans, PHY muxes (`clk_regmap_phy_mux` for PCIe/USB pipe clocks), read-only dividers, and `clk_branch` gates. Typical path is PLL or external PHY clock -> mux/RCG/divider -> branch clock -> export in `gcc_qcs8300_clocks[]`.
- Major functional areas visible here: EMAC0 clocks (`phy_aux`, `ptp`, `rgmii`), five GP clocks, two PCIe controller clock groups, three QUPv3 wrapper groups, SDCC1, UFS PHY clocks, USB2/USB3 primary clocks, plus several interconnect/AXI/AHB throttling and graphics/video/display branch gates.
- ABI/integration role: `gcc_qcs8300_clocks[]`, `gcc_qcs8300_gdscs[]`, and `gcc_qcs8300_resets[]` are the exported index-based tables keyed by the dt-binding header. That makes the binding header and these array positions tightly coupled for all downstream clock/reset consumers.
- Power/reset dependencies: six `gdsc` domains are registered (`EMAC0`, `PCIE_0`, `PCIE_1`, `UFS_PHY`, `USB20_PRIM`, `USB30_PRIM`). Reset coverage includes PCIe core/PHY/link-down blocks, USB PHY variants, SDCC1, UFS PHY, video reset, and AXI reset bits.
- Probe behavior: `gcc_qcs8300_probe()` maps the regmap, registers DFS on all QUPv3 serial clock RCGs plus `wrap3_s0`, force-enables several always-on branch clocks by raw register offsets for camera/display/GPU/video, sets `FORCE_MEM_CORE_ON` for `gcc_ufs_phy_ice_core_clk`, then calls `qcom_cc_really_probe()`.
- Risks: this is a large hand-authored register map with many magic offsets and per-clock halt policies (`BRANCH_HALT`, `_VOTED`, `_SKIP`, `_DELAY`), so copy/paste or offset drift is the main maintenance hazard. Probe-time raw offset enables bypass symbolic clock objects, which is efficient but makes auditability weaker. The dt-binding index contract is also brittle: any reorder in the exported arrays would break consumers.
- Study notes: read it in layers. First inspect PLL roots and parent maps, then one subsystem end-to-end, for example `gcc_ufs_phy_ice_core_clk_src` -> `gcc_ufs_phy_ice_core_clk` -> `gcc_qcs8300_clocks[]` -> `FORCE_MEM_CORE_ON` probe tweak. The QUPv3 blocks are mostly templated clones; differences mainly live in `cmd_rcgr`, parent set, and `freq_tbl`.
