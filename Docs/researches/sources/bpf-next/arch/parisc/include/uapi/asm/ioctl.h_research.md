# Research: sources/bpf-next/arch/parisc/include/uapi/asm/ioctl.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/ioctl.h`
Purpose: PA-RISC ioctl encoding constants.

Important symbols/configuration:
- Documents 32-bit ioctl layout and size limitations.
- Sets `_IOC_NONE`, `_IOC_WRITE`, `_IOC_READ`.
- Defers remaining encoding to generic header.

Dependencies/integration:
- Base header for arch ioctl number construction.

Risks/study notes:
- Comments note max parameter size effectively limited to 16 KiB - 1.
