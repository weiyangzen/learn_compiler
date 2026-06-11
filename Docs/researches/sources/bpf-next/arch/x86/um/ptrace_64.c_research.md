# Research: sources/bpf-next/arch/x86/um/ptrace_64.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/ptrace_64.c`
Purpose: 64-bit UML ptrace backend for register access and `PTRACE_ARCH_PRCTL`. Important symbols: `putreg()`, `getreg()`, `poke_user()`, `peek_user()`, `subarch_ptrace()`, `FLAG_MASK`, `reg_offsets[]`. Dependencies: x86_64 ptrace ABI, `arch_prctl()`, regset helpers. Integration role: user-visible register mutation layer for 64-bit UML tasks. Risks/study notes: FS/GS base values are range-validated; address alignment checks still use 4-byte granularity even on 64-bit paths, mirroring existing ptrace ABI expectations.
