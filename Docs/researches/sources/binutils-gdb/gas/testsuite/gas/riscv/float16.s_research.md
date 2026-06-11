# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/float16.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/float16.s`
Purpose: broad `.float16` literal parser/encoder test, covering normalized numbers, subnormals, maxima/minima, NaN/Inf, signed zero, vectorized directive operands, and raw `0h:` half-bit patterns. Dependencies are half-precision conversion code and special-value parsing. Risk is rounding boundary mistakes or special-case spelling regressions; study note: the explicit `qNaN`/`sNaN` hex forms are useful anchors.
