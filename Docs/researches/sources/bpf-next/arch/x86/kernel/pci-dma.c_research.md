# Research: sources/bpf-next/arch/x86/kernel/pci-dma.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/pci-dma.c`
- Purpose: early x86 PCI DMA/IOMMU setup, including SWIOTLB enablement, Xen DMA path, boot parameter parsing, and a VIA DAC quirk.
- Important symbols/config: global `dma_ops`, `panic_on_overflow`, `force_iommu`, `iommu_merge`, `no_iommu`, `iommu_detected`, `x86_swiotlb_enable`; init paths `pci_iommu_alloc()`, `pci_iommu_init()`, `iommu_setup()`. `CONFIG_SWIOTLB`, `CONFIG_SWIOTLB_XEN`, `CONFIG_IOMMU_DEBUG`, `CONFIG_PCI` alter behavior.
- Dependencies/integration: consults CC/SEV memory-encryption attributes, AMD and Intel IOMMU detection, GART init, Xen SWIOTLB remap, and `x86_init.iommu.iommu_init()`. Boot arg `iommu=` is parsed via `early_param`.
- Risks: option parsing is order-sensitive and mutates multiple globals; enabling bounce buffering for encrypted guests is mandatory for correctness. `dma_ops` can be replaced early by Xen-specific ops.
- Study notes: key split is allocation-time detection (`pci_iommu_alloc`) versus later activation/reporting (`pci_iommu_init`).
