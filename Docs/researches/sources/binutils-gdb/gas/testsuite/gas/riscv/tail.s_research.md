# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/tail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/tail.s`
Purpose: tests `tail` pseudo expansion under two arch settings: plain `rv32i` and `rv32i_zicfilp`. Integration role is control-transfer macro lowering and extension interaction. Risk is tail-call expansion changing when extra control-flow-related extensions are enabled.
