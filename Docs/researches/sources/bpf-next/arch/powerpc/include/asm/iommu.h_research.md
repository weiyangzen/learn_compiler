# Research: sources/bpf-next/arch/powerpc/include/asm/iommu.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/iommu.h`
- Purpose: PowerPC IOMMU/TCE core type and API definitions for DMA mapping and VFIO-style table management.
- Important symbols: page-size macros, `struct iommu_table_ops`, `struct iommu_pool`, `struct iommu_table`, PPC64 group abstractions `struct iommu_table_group[_ops]`, helpers `get_iommu_order()`, DMA/IOMMU mapping APIs `ppc_iommu_map_sg()`, `iommu_alloc_coherent()`, `iommu_map_phys()`, table init/refcounting, VFIO-related param-check macros.
- Dependencies/integration: ties together device archdata, DMA API, PCI host bridges, platform-specific TCE ops, iommu_group/IOMMU API, and pSeries/dart/pasemi early init.
- Risks/study notes: the table/group split is important: groups model ownership and DMA windows, tables model concrete TCE storage. Userspace-visible TCE views (`it_userspace`) and exchange APIs are guarded by `CONFIG_IOMMU_API`.
