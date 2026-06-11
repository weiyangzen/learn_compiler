# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips-warn-branch-delay-1.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-warn-branch-delay-1.s`
Purpose: tests warning/correct expansion behavior for fixed-size microMIPS branch delay slots when the slot instruction is `nop`, a large-constant macro branch (`bgt`), `jals`, or `balign`. Important config is `.set dspr2`, `.set noreorder`, `.set noat`; risk is the assembler accidentally expanding a slot instruction beyond the allowed size.
