# Research: sources/bpf-next/drivers/iommu/iommufd/hw_pagetable.c

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/hw_pagetable.c`
- Purpose: allocates, finalizes, aborts, and destroys paging and nested HW page-table objects, then exposes dirty-tracking and invalidation ioctls over them.
- Key symbols: `iommufd_hwpt_paging_alloc()`, `iommufd_hwpt_nested_alloc()`, `iommufd_viommu_alloc_hwpt_nested()`, `iommufd_hwpt_alloc()`, `iommufd_hwpt_set_dirty_tracking()`, `iommufd_hwpt_get_dirty_bitmap()`, `iommufd_hwpt_invalidate()`.
- Dependencies: low-level `iommu_ops` domain allocators (`domain_alloc_paging_flags`, `domain_alloc_nested`), `io_pagetable` domain registration, optional fault object hookup, and viommu ops for nested domains/invalidation.
- Integration role: converts userspace object references (`IOAS`, `HWPT_PAGING`, `VIOMMU`) into concrete `iommu_domain` instances tracked by iommufd objects.
- Risks: `immediate_attach` is a compatibility workaround for drivers that cannot finish domain creation detached; that makes attach ordering significant.
- Study notes: cache-coherency enforcement is fixed at HWPT creation time and can reject reuse across devices with different coherency requirements; nested HWPT creation validates parent compatibility and expected domain type.
