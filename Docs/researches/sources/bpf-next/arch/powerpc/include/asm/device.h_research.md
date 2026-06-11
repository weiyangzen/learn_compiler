# Research: sources/bpf-next/arch/powerpc/include/asm/device.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/device.h`
Purpose: powerpc-specific `struct device` / `platform_device` arch extensions, mainly for DMA and PCI metadata. It stores both direct DMA offset and IOMMU linkage.
Key symbols/config: `struct dev_archdata` fields `dma_offset`, `iommu_table_base`, `pci_data`, `edev`, `fail_iommu`, `iov_data`; `struct pdev_archdata` fields `dma_mask`, `priv`.
Integration/risk/study: The comment notes a past union became separate fields to support hybrid DMA ops. This struct is ABI-like within the kernel and affects DMA translation helpers.
