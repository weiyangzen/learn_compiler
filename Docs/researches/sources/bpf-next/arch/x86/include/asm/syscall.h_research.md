# Research: sources/bpf-next/arch/x86/include/asm/syscall.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/syscall.h`
- x86 syscall register accessors and ABI mapping. Exposes syscall tables and dispatch prototypes, plus helpers for nr/error/return-value/argument get/set across x86-32, x86-64, and ia32 compat.
- Integration is tracing, seccomp, audit, ptrace, and syscall entry code. Risks: compat handling depends on `TS_COMPAT` and `TS_I386_REGS_POKED`; 64-bit and compat argument register orders differ materially.
