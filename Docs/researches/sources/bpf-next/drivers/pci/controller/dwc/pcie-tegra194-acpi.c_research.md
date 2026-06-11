# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-tegra194-acpi.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-tegra194-acpi.c`
- Purpose: ACPI/ECAM quirk layer for Tegra194 PCIe host controllers, providing custom config-space mapping via outbound iATU programming.
- Important symbols/configuration: `struct tegra194_pcie_ecam` stores three windows within the ECAM resource: config, iATU, and DBI. `tegra194_map_bus()` returns DBI space for bus 0 slot 0, rejects unsupported slot accesses, and programs outbound ATU region 0 for CFG0/CFG1 transactions on non-root buses.
- Dependencies: PCI ECAM core, generic config read/write, and DWC iATU register definitions/macros from `pcie-designware.h`.
- Integration role: Used by ACPI host-bridge creation to translate generic ECAM accesses into the Tegra-specific split layout where iATU and DBI live adjacent to config space.
- Risks: ATU programming happens on every mapped config access for non-root buses, so correctness depends on exclusive use and expected serialized config transactions. Only one outbound window/index is used.
- Study notes: This file is narrowly scoped: it is not a full controller driver, only the ACPI config-window implementation.
