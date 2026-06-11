# Research: sources/bpf-next/drivers/vfio/platform/vfio_platform_common.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/vfio_platform_common.c`
Purpose: shared implementation for VFIO platform devices covering reset discovery, region enumeration, IRQ lifecycle, ioctl handling, and MMIO access/mmap. Important pieces are the reset registry (`reset_list`, `vfio_platform_lookup_reset()`, `request_module("vfio-reset:%s")`), ACPI `_RST` support, region offset ABI (`VFIO_PLATFORM_INDEX_TO_OFFSET`), and `vfio_platform_open_device()/close_device()`. Integration role: this is the hub used by both `vfio_platform.c` and `vfio_amba.c`, plus the reset helper modules and IRQ code. Risks/study notes: PIO access is explicitly unimplemented, MMIO mappings are lazily `ioremap()`’d and retained until close, and reset failures are tolerated only when `reset_required` is false.
