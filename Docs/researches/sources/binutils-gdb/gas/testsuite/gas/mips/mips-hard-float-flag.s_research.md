# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-hard-float-flag.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hard-float-flag.s`
Purpose: tests `.set softfloat` / `.set hardfloat` push-pop handling while still assembling floating-point instructions. Integration role is state-flag regression analogous to `mips-double-float-flag.s`; risk is only that flag restoration leaks across push/pop boundaries.
