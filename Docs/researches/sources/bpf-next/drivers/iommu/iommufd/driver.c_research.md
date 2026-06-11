# Research: sources/bpf-next/drivers/iommu/iommufd/driver.c

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/driver.c`
- Purpose: exports driver-facing helpers that sit beside the main userspace API, including object dependency refcounting, mmap-offset allocation, vdevice lookup, vIOMMU event injection, and software-MSI mapping/install helpers.
- Key symbols: `_iommufd_object_depend()`, `_iommufd_object_undepend()`, `_iommufd_alloc_mmap()`, `_iommufd_destroy_mmap()`, `iommufd_viommu_find_dev()`, `iommufd_viommu_get_vdev_id()`, `iommufd_viommu_report_event()`, `iommufd_sw_msi_install()`, `iommufd_sw_msi()`.
- Dependencies: internal object model, maple-tree mmap allocator, vIOMMU/eventq structures, attach-handle lookup from the IOMMU core, and `iommu_map()` for MMIO MSI page installation.
- Integration role: intended for other kernel drivers/modules importing namespace `IOMMUFD`; this is the “shared library” layer rather than the uAPI ioctl layer.
- Risks: dependency helpers only bump/refdrop `users` and enforce same-type dependencies, so higher-level destroy ordering is still the caller’s job; vIOMMU events degrade to lost-event headers on queue pressure or allocation failure.
- Study note: `_iommufd_alloc_mmap()` intentionally avoids returning offset 0 by starting allocations after the first page.
