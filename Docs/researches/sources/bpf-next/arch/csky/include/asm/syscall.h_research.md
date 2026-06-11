# Research: sources/bpf-next/arch/csky/include/asm/syscall.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/syscall.h`
Implements the generic syscall inspection/mutation API for C-SKY pt_regs. Core helpers are `syscall_get_nr`, `syscall_set_nr`, rollback, error/return extraction, 6-argument load/store, and `syscall_get_arch`; dependencies are register ABI macros and audit constants. This feeds ptrace/seccomp/audit/tracepoints; risk is argument packing correctness, especially `orig_a0`.
