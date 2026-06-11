# Research: sources/bpf-next/drivers/acpi/viot.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/viot.c`
Purpose: Parses ACPI VIOT and connects endpoints to para-virtual IOMMUs before DMA setup, so endpoint probing can defer until the referenced IOMMU is ready.

Important symbols/configuration: `struct viot_iommu` stores table offset and resolved `fwnode`; `struct viot_endpoint` stores either PCI ranges or MMIO base plus endpoint ID. Global lists: `viot_iommus`, `viot_pci_ranges`, `viot_mmio_endpoints`. `viot_check_bounds()` validates node offsets/lengths. `acpi_viot_early_init()` requests PCI ACS if VIOT exists. `acpi_viot_init()` parses the table. `viot_iommu_configure()` is the runtime entry point for DMA setup.

Dependencies: ACPI VIOT table formats, PCI lookup (`pci_get_domain_bus_and_slot`), ACPI resource lookup for MMIO IOMMUs, firmware node plumbing, and `acpi_iommu_fwspec_init()`. Virtio-IOMMU support is checked with `CONFIG_VIRTIO_IOMMU`.

Integration role: Hooks into generic DMA configuration flow. For PCI devices it walks DMA aliases and computes endpoint IDs relative to VIOT ranges; for platform devices it matches by first MMIO resource start address.

Risks: `acpi_viot_init()` leaks the table reference if `viot_parse_node()` fails early because it returns without `acpi_put_table(hdr)`. Matching MMIO endpoints by exact base address is brittle if firmware resources differ. The parser tolerates unknown nodes and missing IOMMU nodes, which is forward-compatible but can hide firmware problems.

Study notes: Fwnodes may be synthesized for PCI IOMMUs lacking ACPI description, which is critical for later IOMMU subsystem identity matching.
