# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips-size-0.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-size-0.s`
Purpose: explicit-size-override testbed for `16`/`32` suffixed microMIPS forms across ALU ops, branches, delay slots, and shifts, plus deliberate error cases for mapped immediates and `addiusp16`. Important symbols are `bar` and the `noreorder` blocks; risk is size-forcing semantics overriding normal macro choices incorrectly.
