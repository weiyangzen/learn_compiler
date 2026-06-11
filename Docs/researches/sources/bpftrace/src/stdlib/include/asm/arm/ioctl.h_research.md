# Research: sources/bpftrace/src/stdlib/include/asm/arm/ioctl.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm/ioctl.h`
Purpose: ARM-local ioctl macro header; content is effectively the generic implementation. Important symbols: `_IOC_*`, `_IO*` macro family. Dependencies: none beyond preprocessing. Integration: provides `<asm/ioctl.h>` resolution for ARM without needing a host sysroot. Risks/study notes: arch-local duplication means future upstream ioctl-bit changes would need manual sync.
