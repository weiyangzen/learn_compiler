# Research: sources/bpf-next/include/linux/iommu.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iommu.h`
- Purpose: primary kernel IOMMU API and type system, covering domains, device ops, fault handling, dirty tracking, groups, SVA/PASID, reserved regions, attach flows, and many config-sensitive stubs.
- Important symbols/config: permission flags `IOMMU_READ/WRITE/CACHE/NOEXEC/MMIO/PRIV`; `struct iommu_domain`, `iommu_ops`, `iommu_domain_ops`, `iommu_device`, `iommu_fault_param`, `iommu_iotlb_gather`, `iommu_dirty_bitmap`, `iommu_fwspec`, `iommu_sva`; domain types `IOMMU_DOMAIN_*`; helpers for TLB gather/dirty recording and large user-copy helpers for iommufd driver data.
- Dependencies/integration/risks/study notes: this is the nexus for generic DMA, page-table backends, IOPF, iommufd, MSI remapping, and SVA. Risks are mostly semantic complexity: many operations are optional; feature behavior changes drastically under `CONFIG_IOMMU_API`, `CONFIG_IOMMU_MM_DATA`, `CONFIG_IOMMU_IOPF`, `CONFIG_IOMMU_DMA`, etc.; and several helpers reset state (`iommu_iotlb_sync()` reinitializes the gather). Good study targets are the separation between core ops vs domain ops, and the explicit lifetime/ownership comments.
