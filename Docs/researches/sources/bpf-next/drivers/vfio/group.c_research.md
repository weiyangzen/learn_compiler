# Research: sources/bpf-next/drivers/vfio/group.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/group.c`
- Purpose: implements VFIO group devices `/dev/vfio/$GROUP`, group/container/iommufd binding, per-group device-fd creation, and group lifetime management.
- Important symbols/config: `struct vfio_group` lifecycle via `vfio_group_alloc/create/remove`; group ioctls `GET_DEVICE_FD`, `GET_STATUS`, `SET_CONTAINER`, `UNSET_CONTAINER`; `vfio_df_group_open/close()` bridge group fds to per-device files.
- Dependencies/integration: interfaces with `container.c` for legacy container mode, with iommufd compatibility helpers, and with VFIO core device registration lists. The class `vfio_class` creates group devnodes.
- Risks: multiple mutually exclusive ownership modes exist (`container`, `iommufd`, cdev device opens); noiommu groups are privileged and can taint the kernel; teardown must handle unplug races while sysfs/cdev naming stays unique.
- Study notes: this is the center of the legacy VFIO API. Follow `vfio_group_ioctl_set_container()` and `vfio_device_open_file()` for the user-facing control flow.
