# Research: sources/bpftrace/src/stdlib/include/asm/riscv/bitsperlong.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/riscv/bitsperlong.h`
Purpose: derive RISC-V word size from pointer width. Important symbols: `__BITS_PER_LONG (__SIZEOF_POINTER__ * 8)` plus `asm-generic/bitsperlong.h`. Integration role: foundational config header used by other ABI headers such as `posix_types.h` and `swab.h`. Risks/study notes: assumes pointer size fully determines kernel/userspace long width for this surface.
