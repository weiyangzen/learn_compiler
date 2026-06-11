# Research: sources/bpf-next/drivers/vfio/cdx/main.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/cdx/main.c`
- Purpose: VFIO group device driver for CDX bus devices, exposing resource regions, optional MSI IRQs, bus-master feature control, reset, and mmap.
- Important symbols/config: `vfio_cdx_open_device()` snapshots resource descriptors into `vdev->regions`; ioctls include `VFIO_DEVICE_GET_INFO`, `GET_IRQ_INFO`, `SET_IRQS`, `RESET`; `vfio_cdx_mmap()` uses a 40-bit offset scheme via `VFIO_CDX_OFFSET_SHIFT`.
- Dependencies/integration: depends on CDX core APIs (`cdx_dev_reset`, `cdx_clear_master`, `cdx_set_master`, resource arrays) and VFIO physical iommufd attach helpers.
- Risks: region mmaps are only allowed for page-aligned resources; bus-master feature ioctl is only present if `cdx_clear_master()` succeeded at open; IRQ count is exposed as a single VFIO index even though multiple MSI vectors may exist.
- Study notes: open/reset/close are significant here because `open_device()` both builds the VFIO region table and probes whether bus-master enable/disable control is supported.
