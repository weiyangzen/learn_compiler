# Research: sources/bpf-next/arch/mips/include/asm/asmmacro-32.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/asmmacro-32.h`
Purpose: 32-bit assembly macros for FPU save/restore and non-scratch register context save/restore. Key symbols: `fpu_save_single`, `fpu_restore_single`, `cpu_save_nonscratch`, `cpu_restore_nonscratch`. Dependencies/integration: relies on generated thread-structure offsets and 32-bit floating-point register layout. Study note: FPU helpers save only even registers in doubleword form for single-format mode.
