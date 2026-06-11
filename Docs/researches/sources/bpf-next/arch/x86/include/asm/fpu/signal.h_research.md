# Research: sources/bpf-next/arch/x86/include/asm/fpu/signal.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fpu/signal.h`
Declares signal-frame conversion/allocation/restore helpers for x86 FPU state, including 32-bit compat layout handling. It sits on the user ABI boundary for signal delivery and `sigreturn`; risks center on frame sizing, compat structure differences, and correct PKRU/fpreg restore semantics.
