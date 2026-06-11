# Research: sources/bpf-next/arch/mips/include/asm/asmmacro-64.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/asmmacro-64.h`
Purpose: 64-bit assembly macros for non-scratch register context save/restore. Key symbols: `cpu_save_nonscratch`, `cpu_restore_nonscratch`. Dependencies/integration: uses thread offsets with `LONG_S/LONG_L` abstractions. Study note: unlike the 32-bit variant, this header does not contain separate FPU macros.
