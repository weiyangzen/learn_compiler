# Research: sources/bpf-next/drivers/vfio/container.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/container.c`
- Purpose: implements the legacy VFIO container `/dev/vfio/vfio`, IOMMU driver registration, container/group attachment, and container-scoped DMA helper dispatch.
- Important symbols/config: `struct vfio_container`; driver registry via `vfio_register_iommu_driver()`; built-in `vfio_noiommu_ops`; main ioctls `VFIO_GET_API_VERSION`, `CHECK_EXTENSION`, `SET_IOMMU`.
- Dependencies/integration: groups attach through `vfio_container_attach_group()` from `group.c`; backend IOMMU drivers plug in via `struct vfio_iommu_driver_ops`; device helpers (`pin_pages`, `dma_rw`) forward into the selected IOMMU driver.
- Risks: container privilege is intentionally coupled to having groups attached; noiommu and real-IOMMU groups must not mix; attach/unwind logic across multiple groups must stay symmetric.
- Study notes: this file is the legacy mediation layer; the newer cdev+iommufd path bypasses most of it. Follow `SET_IOMMU` and `vfio_group_detach_container()` for lifecycle edges.
