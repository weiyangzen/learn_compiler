# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zvbb.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvbb.s`
Purpose: positive vector-bitmanip coverage for `Zvbb`. Symbols/config: no label needed; tests masked/unmasked `vandn`, bit-reverse, byte-reverse, clz/ctz/cpop, rotates, and widening shift-left with vv/vx/vi forms. Dependencies/integration: depends on vector syntax, mask operand parsing, and immediate range acceptance. Risks/study: good breadth; duplicated `vrev8` lines suggest intentional stability checking rather than extra semantics.
