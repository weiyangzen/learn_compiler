# Research: sources/bpf-next/drivers/vfio/vfio.h

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/vfio.h`
Purpose: internal VFIO core header, not the userspace UAPI one. It defines `vfio_device_file`, `vfio_group`, `vfio_iommu_driver_ops`, and many config-gated helpers for groups, containers, IOMMUFD, cdev, virqfd, KVM, and debugfs. Integration role: it is the central internal contract shared by `vfio_main.c`, IOMMU drivers, virqfd, and bus-specific VFIO drivers. Study note: a large amount of behavior is compile-time selected through `#if IS_ENABLED(...)` stubs, so call sites often compile to no-ops or `-EOPNOTSUPP` depending on kernel config.
