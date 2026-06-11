# Research: sources/bpf-next/arch/mips/include/asm/asmmacro.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/asmmacro.h`
Purpose: large collection of shared assembly macros for IRQ state, FPU/MSA save/restore, encoded instructions, and toolchain fallbacks. Key symbols: `local_irq_enable/disable`, `fpu_save_double`, `fpu_restore_double`, many MSA helpers/macros, `_EXT`, `DMT/EMT/DVPE/EVPE/MFTR/MTTR`. Dependencies/integration: included by low-level exception/context-switch assembly and adapts behavior to CPU/toolchain feature configs. Risks/study: heavy feature branching means correctness depends on config/toolchain combinations; MSA fallback paths emit raw instruction encodings.
