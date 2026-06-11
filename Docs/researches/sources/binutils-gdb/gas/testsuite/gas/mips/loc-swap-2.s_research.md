# Research: sources/binutils-gdb/gas/testsuite/gas/mips/loc-swap-2.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/loc-swap-2.s`
Purpose: DWARF location test around consecutive `.loc` directives, branch-like instructions, and procedure metadata. Important symbols/config are `.file`, `.cfi_startproc`, `.ent`, `.type`, `.loc`, `bnez`, and `jr`; risk is that location state changes can be misplaced if the assembler swaps or folds instructions near control flow.
