# Research: sources/bpf-next/drivers/acpi/arm64/iort.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/iort.c`
- Purpose: large ARM64 ACPI IORT implementation covering device-to-IOMMU/MSI translation, platform-device creation for SMMUs/PMCGs, DMA limits, and reserved-region discovery.
- Important symbols/configuration: persistent `iort_table`; node/fwnode association helpers (`iort_set_fwnode()`, `iort_get_fwnode()`); translation core (`iort_node_map_id()`, `iort_node_map_platform_id()`); public APIs such as `iort_msi_map_id()`, `iort_msi_xlate()`, `iort_iommu_configure_id()`, `iort_dma_get_ranges()`, `iort_iommu_get_resv_regions()`, `acpi_iort_dma_get_max_cpu_address()`; platform-device config tables for SMMUv3/SMMU/PMCG.
- Dependencies: ACPI IORT table structures, IRQ/GSI APIs, IOMMU core, PCI, DMA configuration, ACPI static fwnodes, irq domains, optional SMMU/SMMUv3 drivers.
- Integration role: this is the ARM64 firmware-to-kernel topology translator. It maps named components, IWB nodes, PCI root complexes, SMMUs, ITS groups, PMCGs, RMR nodes, and DMA limits into runtime kernel objects and lookup services.
- Risks: complexity is high, especially around ID mapping semantics and firmware quirks. The code explicitly handles `id_count` off-by-one ambiguity, invalid special mapping indexes, overlapping mappings, and malformed node traversal. Some paths intentionally keep the ACPI table permanently mapped because platform data stores raw node pointers.
- Study notes: separate the file mentally into four layers: fwnode/domain bookkeeping, ID translation algorithms, runtime query APIs for DMA/MSI/IOMMU, and late platform-device instantiation for IORT-described hardware blocks.
