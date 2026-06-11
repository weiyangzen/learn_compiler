# Research: sources/bpftrace/src/stdlib/include/asm/riscv/errno.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/riscv/errno.h`
Purpose: expose RISC-V errno numeric assignments beyond `errno-base.h`. Important symbols: defines `EDEADLK` through `EHWPOISON`, plus aliases like `EWOULDBLOCK` and `EDEADLOCK`. Integration role: UAPI constant surface for syscall/libc compatibility; numeric stability matters for ABI. Risks/study notes: essentially a literal table, so divergence from kernel/libc source of truth would be the main hazard.
