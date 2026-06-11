# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-hilo.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-hilo.s`
Purpose: MIPS16 counterpart to the classic hi/lo tests, synthesizing addresses via `li %hi`, `sll 16`, and `addiu %lo`, then using them in loads. Important symbols mirror `mips-hilo.s`; risk is MIPS16 macro expansion for large constants and preserving correct `%hi/%lo` carry behavior in compact instruction sequences.
