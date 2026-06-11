# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips.s`
Purpose: omnibus microMIPS assembler regression file covering compact/noncompact instruction forms, pseudos, branches, CP0/CP1/CP2, loads/stores, paired-single FP, MIPS64R2 extensions, delay slots, and special-case spec instructions. Important configuration includes `.set micromips`, conditional `compact`/`insn32`, macro `DSNOP`, and later mode changes (`mips64r2`, `noreorder`); risk is extremely broad, but especially instruction-size selection, macro expansion, and relocation behavior across mixed ISA modes.
