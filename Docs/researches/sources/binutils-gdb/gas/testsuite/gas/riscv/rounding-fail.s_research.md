# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/rounding-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/rounding-fail.s`
Purpose: negative syntax test for FP rounding-mode operand parsing. Both instructions end with a dangling comma after the source operands, which should trigger an error. Risk is lenient parsing accepting incomplete rounding specs.
