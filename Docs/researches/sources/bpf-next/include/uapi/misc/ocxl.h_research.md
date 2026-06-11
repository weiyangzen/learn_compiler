# Research: sources/bpf-next/include/uapi/misc/ocxl.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/misc/ocxl.h`
Purpose: OpenCAPI Accelerator (ocxl) userspace ABI for attach, IRQ management, metadata, feature discovery, and kernel event reporting. Important symbols are event types and payload structs, attach/metadata/p9-wait/features/irq-fd structs, and `OCXL_IOCTL_*` definitions. Dependencies: `linux/types.h`, `linux/ioctl.h`; integration role is AFU context lifecycle and event handling. Risks: metadata struct is versioned but fixed-size with reserved expansion slots, so callers must gate field use on `version`.
