# Research: sources/bpf-next/arch/microblaze/include/asm/syscall.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/syscall.h`
Purpose: syscall register ABI helpers for tracing/audit/seccomp. It defines syscall number source `r12`, return/error in `r3`, argument extraction from `r5`-`r10`, and declares `do_syscall_trace_enter/leave`; `syscall_get_arch()` returns `AUDIT_ARCH_MICROBLAZE`. Study note: the explicit arg-switch helper is the key place to confirm calling convention.
