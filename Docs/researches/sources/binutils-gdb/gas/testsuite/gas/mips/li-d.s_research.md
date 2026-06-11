# Research: sources/binutils-gdb/gas/testsuite/gas/mips/li-d.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/li-d.s`
Purpose: checks `li.d` macro expansion across ISA/FPU mode combinations, using values whose double representation exercises all-zero, upper-half-only, and lower-half-only cases. Important configuration is repeated `.set mips1/mips2/mips32r2/mips3` and `.set fp=32/64/xx`; risk is mode-specific register pairing or incorrect constant materialization for GPR vs FPR destinations.
