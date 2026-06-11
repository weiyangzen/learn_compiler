# Research: sources/bpf-next/drivers/i3c/master/Kconfig

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/master/Kconfig`
- Purpose: Kconfig menu for concrete I3C master-controller drivers.
- Important symbols/config: entries for ADI, Cadence, Synopsys DW, ASPEED AST2600, Silvaco, MIPI HCI, HCI PCI, and Renesas controllers; many depend on `HAS_IOMEM`, some on platform architecture or `PCI`.
- Dependencies: `AST2600_I3C_MASTER` depends on `DW_I3C_MASTER`; `MIPI_I3C_HCI_PCI` depends on `MIPI_I3C_HCI` and selects `MFD_CORE`.
- Integration role: exposes hardware backends that plug into the generic core in `master.c`.
- Risks: some drivers are architecture-restricted because they need `readsl()/writesl()` or specific platform support; HCI is explicitly marked experimental.
- Study notes: the help text often reveals whether a driver is standalone or a wrapper over another IP block, e.g. AST2600 over DW.
