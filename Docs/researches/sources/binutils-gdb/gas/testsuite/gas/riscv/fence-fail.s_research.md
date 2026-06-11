# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/fence-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fence-fail.s`
Purpose: negative syntax test for malformed `fence` operand lists. The three cases omit predecessor and/or successor sets in invalid ways, so parser diagnostics are the target. Risk is accepting ambiguous memory-order syntax.
