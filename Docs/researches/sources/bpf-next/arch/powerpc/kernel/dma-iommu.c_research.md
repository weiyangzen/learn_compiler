# Research: sources/bpf-next/arch/powerpc/kernel/dma-iommu.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/dma-iommu.c`
- Purpose: default DMA-mapping implementation for PowerPC buses using IOMMU, with direct-map bypass helpers when available.
- Important symbols: direct-map predicates under `CONFIG_ARCH_HAS_DMA_MAP_DIRECT`, coherent/map/unmap helpers, `dma_iommu_dma_supported()`, `dma_iommu_get_required_mask()`, and exported `dma_iommu_ops`.
- Dependencies: generic DMA helpers, `asm/iommu.h`, PCI host bridge controller ops (`iommu_bypass_supported`), `get_iommu_table_base()`, and ppc-specific SG mappers.
- Integration role: provides the arch `dma_map_ops` used when devices need TCE/IOMMU-backed DMA, while allowing direct DMA for pre-mapped RAM within `bus_dma_limit`.
- Risks/study notes: bypass mode mutates `dev->dma_ops_bypass`; required-mask computation depends on IOMMU table geometry; SG direct-map checks use end-address arithmetic, so off-by-one assumptions matter.
