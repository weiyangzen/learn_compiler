# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/Kconfig

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/Kconfig`
Purpose: configuration entry points for DPAA2 Ethernet, optional DCB, PTP clock, and switch support. Important configuration: `FSL_DPAA2_ETH` depends on `FSL_MC_BUS && FSL_MC_DPIO`, selects `PHYLINK`, `PCS_LYNX`, `FSL_XGMAC_MDIO`, and `NET_DEVLINK`; nested `FSL_DPAA2_ETH_DCB` requires `DCB`; `FSL_DPAA2_PTP_CLOCK` and `FSL_DPAA2_SWITCH` add optional modules. Dependencies/integration: ties DPAA2 to the Management Complex bus and DPIO objects rather than the older DPAA QMan/BMan stack. Risks: switch config help has a typo (“Freeescale”), but behavior is straightforward. Study notes: this file explains why the DPAA2 code below includes DCB, devlink, debugfs, and switch/clock side modules.
