# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vector-zvamo.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vector-zvamo.s`
Purpose: positive coverage for T-Head vector AMO instructions, including both value-returning and `x0` discard destinations, word/doubleword widths, and masked/unmasked forms. Dependencies are vector operand parsing plus memory operand and mask handling. Risk is unusual operand ordering and masking syntax.
