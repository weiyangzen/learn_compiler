# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-bi-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-bi-fail.s`
Purpose: negative tests for CORE-V immediate-branch instructions `cv.beqimm`/`cv.bneimm`. It covers wrong operand types and out-of-range comparison immediates beyond `[-16, 15]`. Risk is accepting register operands where immediates are required or mis-checking signed bounds.
