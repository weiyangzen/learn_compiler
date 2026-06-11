# Research: sources/bpf-next/drivers/iommu/iommufd/Kconfig

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/Kconfig`
- Purpose: Kconfig surface for the userspace IOMMUFD API, its hidden driver-core support, VFIO container emulation, and selftest mode.
- Key symbols: `IOMMUFD_DRIVER_CORE`, `IOMMUFD`, `IOMMUFD_VFIO_CONTAINER`, `IOMMUFD_TEST`.
- Dependencies: `IOMMUFD` selects interval-tree helpers plus `IOMMU_API`; test mode additionally depends on debug/fault-injection/runtime-testing knobs and selects `DMA_SHARED_BUFFER` and `IOMMUFD_DRIVER`.
- Integration role: gates whether `/dev/iommu` support and the shared driver-side pieces are built at all.
- Risks: help text explicitly says VFIO-container emulation is incomplete and intended mainly for testing; `IOMMUFD_TEST` is marked dangerous and tied to selftests.
