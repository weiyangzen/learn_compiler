# Research: sources/bpf-next/arch/sh/include/asm/syscalls.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/syscalls.h`
- Purpose/key symbols: SH-specific syscall declarations such as `old_mmap`, `sys_mmap2`, and `sys_cacheflush`, then defers to 32-bit syscall declarations.
- Dependencies/integration/risks: This is the arch syscall declaration surface consumed by core kernel code. `sys_cacheflush` is SH-specific behavior worth following up in implementation.
