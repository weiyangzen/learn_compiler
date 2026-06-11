# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/Kconfig

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/Kconfig`
- Purpose: build-time feature matrix for ENETC/NETC Ethernet drivers and related support modules.
- Important symbols/configuration: `FSL_ENETC_CORE`, `NXP_ENETC_PF_COMMON`, `NXP_NETC_LIB`, `FSL_ENETC`, `NXP_ENETC4`, `FSL_ENETC_VF`, `FSL_ENETC_IERB`, `FSL_ENETC_MDIO`, `FSL_ENETC_PTP_CLOCK`, `FSL_ENETC_QOS`, `NXP_NETC_BLK_CTRL`.
- Dependencies: explicit `depends on` and `select` chains tie PF/VF/PTP/QoS support to PCI, MSI, phylink, MDIO, PTP, and optional NTMP support.
- Integration role: determines which object files from `Makefile` are built and which feature blocks are compiled in `enetc.h` and related sources.
- Risks: `select` usage can force large dependency sets; `FSL_ENETC_PTP_CLOCK` defaults `y` only under specific parent configs, so timestamp code paths must still handle absence cleanly.
- Study notes: useful when interpreting `#ifdef CONFIG_*` paths, especially debugfs, QoS, NTMP, and PTP feature availability.
