# Research: sources/bpf-next/drivers/phy/xilinx/phy-zynqmp.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/xilinx/phy-zynqmp.c`
- Purpose: Xilinx ZynqMP GT driver covering USB, SGMII, SATA, DP, and experimental PCIe, with one PHY object per lane and protocol/reference-clock chosen at OF xlate time.
- Key symbols: `struct xpsgtr_dev`, `struct xpsgtr_phy`, `xpsgtr_xlate()`, `xpsgtr_configure_pll()`, protocol-specific init helpers, DP configure hook `xpsgtr_phy_configure()`, suspend/resume save/restore of ICM and lane registers, and optional TX-termination workaround `xpsgtr_phy_tx_term_fix()`.
- Dependencies/integration/risk: depends on named MMIO resources (`serdes`, `siou`), optional reference clocks `ref0..ref3`, generic PHY/debugfs/runtime PM, and a 4-cell PHY specifier `(lane, type, instance, refclk)`. Risks include protocol/lane validation split between `xpsgtr_set_lane_type()` and `icm_matrix`, USB resume behavior that may skip `phy_init()`, and hard-coded SSC tables/DP voltage mappings that must match hardware requirements precisely.
