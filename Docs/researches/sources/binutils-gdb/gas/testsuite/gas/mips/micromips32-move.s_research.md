# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips32-move.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips32-move.s`
Purpose: tests how `move` maps under `.set micromips` and `.set insn32`, with explicit comparison against `addu`, `daddu`, and `or`. Study note: the file is intentionally tiny so any difference is attributable to pseudo-op preference in 32-bit-only microMIPS mode.
