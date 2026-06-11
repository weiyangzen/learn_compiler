# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-ioctl.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-ioctl.h`
- Purpose: exports VBI service helpers, ioctl ops installer, and core setters for standard/frequency/input.
- Integration role: other driver code reuses these helpers instead of open-coding state transitions.
- Study note: `cx18_service2vbi()` is the public bridge from V4L2 service IDs to the driver’s embedded-VBI type IDs.
