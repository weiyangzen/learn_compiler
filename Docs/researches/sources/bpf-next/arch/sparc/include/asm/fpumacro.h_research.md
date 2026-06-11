# Research: sources/bpf-next/arch/sparc/include/asm/fpumacro.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/fpumacro.h`
Purpose: SPARC64 FPU helper macros and state accessors. Important symbols: `struct fpustate`, `FPUSTATE`, `fprs_read()`, `fprs_write()`. Dependencies: current thread-info layout, VIS/ASI headers. Integration role: used by crypto and other kernel code that transiently uses floating-point/crypto registers. Risks/study notes: `FPUSTATE` assumes `current_thread_info()->fpregs` layout; careless use can corrupt lazy FPU management.
