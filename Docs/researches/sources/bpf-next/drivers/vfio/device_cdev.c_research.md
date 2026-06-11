# Research: sources/bpf-next/drivers/vfio/device_cdev.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/device_cdev.c`
- Purpose: implements the newer VFIO per-device character device open path and iommufd bind/attach/detach ioctls.
- Important symbols/config: `vfio_init_device_cdev()`, `vfio_device_fops_cdev_open()`, `vfio_df_ioctl_bind_iommufd()`, `vfio_df_ioctl_attach_pt()`, `vfio_df_ioctl_detach_pt()`; allocates `device_devt` in `vfio_cdev_init()`.
- Dependencies/integration: tightly coupled to VFIO core device-file helpers (`vfio_allocate_device_file`, `vfio_df_open/close`) and iommufd (`iommufd_ctx_from_fd`, device attach ops). Token UUID validation is delegated to the device driver via `match_token_uuid`.
- Risks: bind is only valid for cdev-backed files, not group-backed ones; access is intentionally blocked until `BIND_IOMMUFD` finishes; cleanup order around KVM ref, iommufd ref, and group blocking matters.
- Study notes: this is the main entry point for the non-legacy VFIO API. The access-grant memory ordering comments are ABI-significant for read/write/ioctl/mmap gating.
