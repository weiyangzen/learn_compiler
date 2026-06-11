# Research: sources/binutils-gdb/sim/testsuite/h8300/orw.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/orw.s`
This is the word-sized companion to `orl.s`, testing `or.w #imm16, r0` on non-plain-H8 targets and `or.w r1, r0` generally. The important study point is that it checks both the 16-bit result and, on wider cores, the preserved upper half of the enclosing `er` registers. Integration is simple and the main risk is the same as `orl.s`: CCR assertions are missing and coverage stops at register operands.
