# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/Makefile

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/Makefile`
- Purpose: maps Kconfig selections to module/object composition.
- Important symbols/configuration: composite objects like `fsl-enetc-core-y := enetc.o enetc_cbdr.o enetc_ethtool.o`, optional additions `fsl-enetc-$(CONFIG_PCI_IOV) += enetc_msg.o`, `nxp-enetc4-$(CONFIG_DEBUG_FS) += enetc4_debugfs.o`.
- Dependencies: directly mirrors Kconfig symbols; `enetc.o` is core logic reused by PF/VF-related modules through shared objects.
- Integration role: shows packaging boundaries: common core, PF common, NTMP library, PF/VF drivers, MDIO, PTP, block control.
- Risks: debugfs support for ENETC4 is compile-time optional and module-local; missing `CONFIG_DEBUG_FS` removes those interfaces entirely.
- Study notes: this file is the quickest way to see which source files form each loadable module.
