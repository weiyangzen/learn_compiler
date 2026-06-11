# Research: sources/bpftrace/src/stdlib/include/asm/mips/ioctl.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/mips/ioctl.h`
Purpose: overrides ioctl bit allocation for MIPS before including the generic encoding macros. Important symbols/configuration: `_IOC_SIZEBITS 13`, `_IOC_DIRBITS 3`, and non-generic `_IOC_NONE/_IOC_READ/_IOC_WRITE` values. Dependencies: `asm-generic/ioctl.h`. Integration: defines MIPS-specific ioctl number ABI. Risks/study notes: ioctl encodings are architecture-specific binary interfaces; these overrides materially change request numbers.
