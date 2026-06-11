# Research: sources/bpf-next/drivers/vfio/platform/vfio_platform.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/vfio_platform.c`
Purpose: generic platform-bus VFIO binder. Key symbols are `reset_required` module parameter, `get_platform_resource()`, `get_platform_irq()`, `vfio_platform_init_dev()`, and the `vfio_platform_ops` table, which forwards open/close/ioctl/read/write/mmap into shared code. Integration is simple: probe allocates a `vfio_platform_device`, registers it as a VFIO group device, enables runtime PM, and stores drvdata. Study note: `reset_required` defaults true and feeds directly into common open/close behavior, so a missing reset provider can block otherwise usable devices.
