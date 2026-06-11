# Research: sources/bpf-next/arch/s390/kernel/cpcmd.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/cpcmd.c`
- Kernel-side z/VM CP command helper built on diagnose 0x8: `__cpcmd()` performs the actual EBCDIC conversion and DIAG call, while `cpcmd()` adds SMP safety and a low-memory bounce buffer for vmalloc/module destinations.
- Depends on DIAG accounting, EBCDIC helpers, and low-level asm macros; integration role is servicing in-kernel CP command users. Study notes: command length is capped at 240 via `BUG_ON`, and the bounce-buffer path exists because DIAG needs physically addressable memory.
