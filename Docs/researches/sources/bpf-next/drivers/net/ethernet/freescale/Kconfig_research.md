# Research: sources/bpf-next/drivers/net/ethernet/freescale/Kconfig

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/Kconfig`
Purpose: top-level Kconfig menu for Freescale/NXP Ethernet drivers. Important configuration: `NET_VENDOR_FREESCALE` gate, major tristates such as `FEC`, `GIANFAR`, `UCC_GETH`, `FSL_PQ_MDIO`, `FSL_XGMAC_MDIO`, and inclusion of subtrees `fs_enet`, `fman`, `dpaa`, `dpaa2`, and `enetc`. Dependencies/integration: ties driver visibility to SoC/arch symbols and selects shared subsystems like `PHYLIB`, `FIXED_PHY`, `PHYLINK`, `CRC32`, `PAGE_POOL`, and optional PTP. Risks: the menu is broad and mixes old and new Freescale families; enablement depends heavily on arch symbols, so build coverage outside those arches comes mostly from `COMPILE_TEST`. Study notes: this file is the build-time entry point for the DPAA/DPAA2 files below.
