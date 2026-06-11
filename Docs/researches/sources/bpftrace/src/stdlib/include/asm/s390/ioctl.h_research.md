# Research: sources/bpftrace/src/stdlib/include/asm/s390/ioctl.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/s390/ioctl.h`
Purpose: generic ioctl encoding layer for s390. Important symbols: `_IOC` field layout, creation macros, decode helpers, and `IOC*` masks. Integration role: shared request-number ABI contract across drivers and user code. Risks/study notes: size/type encoding ties ioctl numbers to exact C type layout; the header intentionally exposes that coupling.
