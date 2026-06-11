# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/Makefile

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/Makefile`
Purpose: build rules for DPAA2 Ethernet-related modules. Important symbols/configuration: `fsl-dpaa2-eth.o` aggregates `dpaa2-eth.o`, `dpaa2-ethtool.o`, `dpni.o`, `dpaa2-eth-devlink.o`, `dpaa2-xsk.o`, with optional DCB and debugfs objects; separate modules exist for PTP, switch, and MAC support. Dependencies/integration: controlled by `CONFIG_FSL_DPAA2_ETH`, `CONFIG_FSL_DPAA2_ETH_DCB`, `CONFIG_DEBUG_FS`, `CONFIG_FSL_DPAA2_PTP_CLOCK`, and `CONFIG_FSL_DPAA2_SWITCH`. Risks: like DPAA, tracing requires `CFLAGS_dpaa2-eth.o := -I$(src)`, so local include layout matters. Study notes: DCB/debugfs/devlink are add-on pieces around the main DPNI datapath object.
