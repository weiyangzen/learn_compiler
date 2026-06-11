# Research: sources/bpftrace/src/stdlib/include/asm-generic/errno.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm-generic/errno.h`
Purpose: extends `errno-base.h` with the broader Linux/generic errno set. Important symbols: Linux-specific `E*` macros such as `ENOSYS`, networking errors, robust mutex errors, and aliases like `EWOULDBLOCK`. Dependencies: `asm-generic/errno-base.h`. Integration: part of the embedded userspace/kernel-ish header surface available to compiled scripts or extensions. Risks/study notes: some architectures override numbering, so this file is only correct where the generic table matches the target ABI.
