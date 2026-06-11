# Research: sources/bpf-next/arch/arm/include/asm/kgdb.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/kgdb.h`
Purpose: ARM KGDB trap/register ABI. Important content includes breakpoint encodings (`GDB_BREAKINST`, `KGDB_BREAKINST`, `KGDB_COMPILED_BREAK`), `arch_kgdb_breakpoint()`, bus-error hooks, and the GDB register-number/layout constants that place CPSR at the expected slot. Depends on ptrace and opcode helpers; this connects ARM exception traps to the remote GDB protocol. Risks/study: trap choice uses undefined instructions rather than SWI to preserve SVC context, which is an important ARM-specific design constraint.
