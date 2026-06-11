# Research: sources/bpf-next/include/linux/of_iommu.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_iommu.h`
- Small OF-to-IOMMU binding shim. It configures IOMMU attachment from a device tree node and exposes reserved-region enumeration.
- Important symbols/config: `of_iommu_configure()` and `of_iommu_get_resv_regions()`. Real support depends on `CONFIG_OF_IOMMU`.
- Dependencies/integration: used during device setup alongside DMA configuration, feeding generic IOMMU code from OF descriptions.
- Risks/study notes: stubbed `of_iommu_configure()` returns `-ENODEV`, which callers must treat as “no OF IOMMU path” rather than necessarily fatal.
