# Research: sources/bpf-next/drivers/vfio/iommufd.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/iommufd.c`
- Purpose: common VFIO helpers for binding physical or emulated VFIO devices to iommufd and attaching IO address spaces/PASIDs.
- Important symbols/config: physical path `vfio_iommufd_physical_bind/unbind/attach_ioas/detach_ioas`; PASID variants; emulated path `vfio_iommufd_emulated_*`; `vfio_iommufd_get_dev_id()` and compat IOAS query helpers.
- Dependencies/integration: wraps exported iommufd APIs and is called from both group/cdev core paths and individual VFIO bus drivers that advertise these standard ops.
- Risks: attach state is tracked in `vdev->iommufd_attached`; PASID bookkeeping uses `ida` and must mirror actual iommufd attachments; noiommu devices intentionally bypass some bind/attach work.
- Study notes: this file is a policy-neutral bridge layer. Bus drivers often just point their `vfio_device_ops` at these helpers.
