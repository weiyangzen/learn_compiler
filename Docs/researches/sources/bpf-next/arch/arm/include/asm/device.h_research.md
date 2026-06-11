# Research: sources/bpf-next/arch/arm/include/asm/device.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/device.h`
Purpose: ARM-specific extensions to `struct device` and platform device archdata. Key fields are optional `dma_iommu_mapping *mapping` and `dma_ops_setup` in `dev_archdata`, plus OMAP-specific `pdev_archdata::od`; `to_dma_iommu_mapping()` abstracts presence. Integration role is DMA/IOMMU plumbing for devices. Risks/study: layout changes with config, so code must use helpers rather than assuming fields exist.
