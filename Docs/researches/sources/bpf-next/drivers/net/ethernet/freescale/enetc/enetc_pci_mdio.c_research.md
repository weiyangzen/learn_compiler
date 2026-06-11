# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pci_mdio.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pci_mdio.c`
- Purpose: standalone PCI driver exposing the central MDIO device as a Linux `mii_bus`.
- Important symbols/configuration: matches Freescale and NETC eMDIO PCI IDs; `enetc_pci_mdio_probe()` maps BAR0, allocates `struct enetc_hw` and `mii_bus`, enables the device, requests BAR0, optionally enables ERR050089 mitigation, then registers the bus from OF; `DEFINE_STATIC_KEY_FALSE(enetc_has_err050089)` owns the global erratum flag.
- Dependencies/integration: reuses low-level MDIO ops from `enetc_mdio.c` and erratum-aware accessors from `enetc_hw.h`; the static key affects all ENETC register accessors that consult it.
- Risks/study notes: probe issues `pcie_flr(pdev)` before enable/registration; lifetime is split between devm allocations and explicit `iounmap`/PCI region teardown; the erratum flag is global, so multiple MDIO devices share one enable/disable reference path.
