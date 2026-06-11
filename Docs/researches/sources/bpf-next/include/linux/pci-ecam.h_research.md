# Research: sources/bpf-next/include/linux/pci-ecam.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-ecam.h`
Purpose: definitions for PCIe ECAM config-space addressing and controller ops. Important symbols are `PCIE_ECAM_*` shift/mask/offset macros, `struct pci_ecam_ops`, `struct pci_config_window`, and constructors/mappers like `pci_ecam_create()` and `pci_ecam_map_bus()`. Dependencies include PCI, kernel, and platform device types; integration role is shared infrastructure for host bridge drivers using ECAM, with optional ACPI quirk ops for broken implementations. Risks/study notes: 32-bit vs 64-bit mapping mode is encoded in the `win`/`winp` union, and architecture/firmware quirks are expected rather than exceptional.
