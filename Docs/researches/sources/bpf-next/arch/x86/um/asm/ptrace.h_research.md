# Research: sources/bpf-next/arch/x86/um/asm/ptrace.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/asm/ptrace.h`
Purpose: common ptrace/register-access API for UML x86. Important symbols: regset enum, `PT_REGS_*` accessors, `regs_return_value()`, 32-bit TLS ptrace hooks, 64-bit `arch_prctl()` declaration. Dependencies: `asm/ptrace-generic.h`, `sysdep` register macros. Integration role: central abstraction layer used by signal, ptrace, sysrq, ELF, and syscall code. Risks/study notes: split between 32-bit and 64-bit includes changes available regsets and helper APIs.
