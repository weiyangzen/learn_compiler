# Research: sources/bpf-next/drivers/iommu/iommufd/Makefile

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/Makefile`
- Purpose: build composition for the iommufd subsystem.
- Key symbols: `iommufd-y` object list, optional `selftest.o`, separate `iommufd_driver-y := driver.o`, and `obj-*` lines keyed off `CONFIG_IOMMUFD`, `CONFIG_IOMMUFD_DRIVER`, and `CONFIG_IOMMUFD_DRIVER_CORE`.
- Dependencies: the feature split mirrors Kconfig, with a userspace-facing core module/object set plus extra driver-shared pieces.
- Integration role: shows that `driver.o` can be built independently of the main `iommufd.o`, and that `iova_bitmap.o` belongs to `CONFIG_IOMMUFD_DRIVER`.
- Study note: manifest order here is a useful roadmap for reading the iommufd implementation units.
