# Research: sources/bpf-next/drivers/vfio/cdx/private.h

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/cdx/private.h`
- Purpose: shared private definitions for the CDX VFIO driver.
- Important symbols/config: `VFIO_CDX_OFFSET_SHIFT`, `vfio_cdx_index_to_offset()`, `struct vfio_cdx_irq`, `struct vfio_cdx_region`, `struct vfio_cdx_device`, `BME_SUPPORT`.
- Dependencies/integration: bridges `main.c` and `intr.c`; compile-time stubs disable IRQ support cleanly when `CONFIG_GENERIC_MSI_IRQ` is absent.
- Risks: the offset encoding is ABI-relevant for mmap and region addressing; the conditional stubs change runtime ioctl behavior to `-EINVAL`.
- Study notes: read this first to understand the per-device state layout and region/IRQ indexing scheme.
