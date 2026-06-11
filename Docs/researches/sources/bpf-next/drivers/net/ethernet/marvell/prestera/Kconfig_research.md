# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/Kconfig

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/Kconfig`
- Purpose: Kconfig entrypoints for the Marvell Prestera switch stack and its PCI transport.
- Important symbols/configuration: `CONFIG_PRESTERA` depends on `NET_SWITCHDEV` and VLAN/bridge support, selects `NET_DEVLINK` and `PHYLINK`; `CONFIG_PRESTERA_PCI` depends on `PCI`, `HAS_IOMEM`, and `PRESTERA`, defaulting to `PRESTERA`.
- Dependencies: switchdev/devlink/phylink subsystems are mandatory at config time.
- Integration role: controls whether the core Prestera switch driver and PCI transport object get built.
- Risks: `default PRESTERA` on the PCI transport means enabling the core tends to enable PCI too unless explicitly overridden.
- Study notes: helpful for understanding why the driver expects switchdev/devlink/phylink infrastructure throughout the visible sources.
