# Research: sources/bpftrace/src/stdlib/include/asm/loongarch/posix_types.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/loongarch/posix_types.h`
Purpose: LoongArch-local copy of generic POSIX kernel typedefs. Important symbols: `__kernel_*` type family, size/ptrdiff selection via `__BITS_PER_LONG`. Dependencies: `asm/bitsperlong.h`. Integration: provides a complete `<asm/posix_types.h>` path for LoongArch. Risks/study notes: duplicated type headers are easy to overlook but directly affect layout and syscall-facing types.
