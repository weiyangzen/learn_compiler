# Research: sources/bpf-next/drivers/net/ethernet/micrel/Kconfig

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/micrel/Kconfig`
- Purpose: Kconfig menu for Micrel Ethernet drivers, unrelated to fbnic but part of the manifest subset.
- Important symbols/config: vendor gate `NET_VENDOR_MICREL`; device options `KS8842`, `KS8851`, `KS8851_MLL`, and `KSZ884X_PCI` with dependency/select clauses.
- Dependencies/integration: controls whether the corresponding Micrel driver objects are built and which common kernel subsystems they require (`SPI`, `PCI`, `PHYLIB`, `PTP_1588_CLOCK_OPTIONAL`, etc.).
- Risks/study notes: `NET_VENDOR_MICREL` has a broad dependency expression and defaults `y`, so the menu is usually visible; actual driver enablement still depends on each child symbol.
