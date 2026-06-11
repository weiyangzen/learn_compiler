# Research: sources/bpf-next/include/linux/iommufd.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iommufd.h`
- Purpose: in-kernel interface for the `iommufd` subsystem, including object model, device binding, access objects, vIOMMU/vDEVICE/HW queue abstractions, and driver-core helper APIs.
- Important symbols/config: `enum iommufd_object_type`; base `struct iommufd_object`; device attach/replace/detach APIs; `struct iommufd_access_ops`; `struct iommufd_viommu`, `iommufd_vdevice`, `iommufd_hw_queue`, and `iommufd_viommu_ops`; config-gated core entry points for ctx lookup, page pin/RW, VFIO compat, object dependencies, and mmap registration; `VIOMMU_STRUCT_SIZE`/`VDEVICE_STRUCT_SIZE`/`HW_QUEUE_STRUCT_SIZE` layout guards.
- Dependencies/integration/risks/study notes: tightly integrated with `iommu.h` and UAPI `linux/iommufd.h`. Main risks are object lifetime/dependency management and strict layout contracts for driver-extended objects. Many helpers return `-EOPNOTSUPP` when `CONFIG_IOMMUFD` or `CONFIG_IOMMUFD_DRIVER_CORE` is off, so drivers must branch cleanly.
