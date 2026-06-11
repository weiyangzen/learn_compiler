# Research: sources/bpf-next/drivers/vfio/vfio_iommu_spapr_tce.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/vfio_iommu_spapr_tce.c`
Purpose: POWER/sPAPR-specific VFIO IOMMU backend implementing TCE mapping, dynamic DMA windows, and EEH operations. Important symbols are `tce_container`, preregistration support (`tce_iommu_register_pages()`), map/unmap builders for v1/v2 (`tce_iommu_build*()`), window creation/removal, and `tce_iommu_ioctl()`. Integration is through `vfio_register_iommu_driver()` and `vfio_iommu_driver_ops`, with attach/detach keyed on `iommu_table_group` compatibility. Risks/study notes: ownership is bound to a single `mm`, v1 only supports one attached group, locked-page accounting is coarse, and many teardown paths depend on correct table/window synchronization.
