# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-hisi.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-hisi.c`
Implements HiSilicon “almost ECAM” host config-space access rather than full DWC glue: root bus accesses are limited to slot 0 and remapped to an alternate RC base, while downstream buses use generic ECAM mapping. Important symbols are `hisi_pcie_map_bus()`, specialized read/write handlers, ACPI init via `acpi_get_rc_resources()`, and platform init via `platform_get_resource(..., 1)`. Integration role is narrow and config-space-centric, bridging platform/ACPI discovery into `pci_ecam_ops`; the main study point is that this file does not touch DWC link/iATU logic at all despite living in this directory.
