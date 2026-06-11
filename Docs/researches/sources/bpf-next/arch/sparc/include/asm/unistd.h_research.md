# Research: sources/bpf-next/arch/sparc/include/asm/unistd.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/unistd.h`
Purpose: syscall-number policy header for SPARC. It includes UAPI numbers, sets `NR_syscalls`, defines arch wants/ignores for generic syscall compat layers, and aliases `__NR_time` for non-32bit-syscall-number builds. Integration is with generic syscall table generation and compat code; risk is ABI-visible if these want/ignore switches drift.
