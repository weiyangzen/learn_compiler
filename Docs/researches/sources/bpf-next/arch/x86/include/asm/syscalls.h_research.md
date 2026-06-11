# Research: sources/bpf-next/arch/x86/include/asm/syscalls.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/syscalls.h`
- Very small arch syscall declaration header, currently only exposing `ksys_ioperm()`.
- Integration role is arch-specific syscall prototype collection. Study note: this subset is intentionally sparse.
