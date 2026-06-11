# Research: sources/bpf-next/include/uapi/misc/uacce/uacce.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/misc/uacce/uacce.h`
Purpose: base UACCE userspace accelerator framework ABI. Important symbols are queue lifecycle ioctls `UACCE_CMD_START_Q`/`PUT_Q`, device flag `UACCE_DEV_SVA`, and `enum uacce_qfrt` for MMIO vs shared regions. Dependencies: `linux/types.h`, `linux/ioctl.h`; integration role is common control plane for userspace accelerator queues. Risk/study note: compact header, but SVA/PASID semantics are foundational for all device-specific extensions layered above it.
