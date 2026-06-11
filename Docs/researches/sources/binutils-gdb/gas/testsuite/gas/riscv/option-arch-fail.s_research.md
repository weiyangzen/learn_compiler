# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/option-arch-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/option-arch-fail.s`
Purpose: negative parser test for `.option arch`. It includes invalid pushes/pops, illegal removals of base ISA parts, malformed version strings, incomplete vendor extension versions, and empty `+`. Integration role is arch-string validation and stack discipline; risk is malformed ISA strings being silently normalized.
