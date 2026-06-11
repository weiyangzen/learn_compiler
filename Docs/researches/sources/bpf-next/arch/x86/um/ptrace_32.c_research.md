# Research: sources/bpf-next/arch/x86/um/ptrace_32.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/ptrace_32.c`
Purpose: 32-bit UML ptrace backend for register access, debug regs, and FP regset requests. Important symbols: `arch_switch_to()`, `putreg()`, `getreg()`, `poke_user()`, `peek_user()`, `subarch_ptrace()`, `FLAG_MASK`, `reg_offsets[]`. Dependencies: TLS switch support, host/user register ABI offsets, regset copy helpers. Integration role: implements `PTRACE_PEEKUSR/POKEUSR`-style semantics and context switch TLS flushing for 32-bit UML. Risks/study notes: segment selector validation is strict; debugreg indices 4/5 are rejected.
