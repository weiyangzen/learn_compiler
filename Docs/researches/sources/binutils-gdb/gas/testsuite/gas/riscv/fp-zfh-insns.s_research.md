# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/fp-zfh-insns.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-zfh-insns.s`
Purpose: positive test for half-precision Zfh instructions, including memory ops, moves, arithmetic, fused ops, integer conversions, cross-format conversions, classification, and comparisons. Important symbols are the `h`-suffixed mnemonics and use of both FP and integer operands. Integration role is parser/encoder coverage for a newer extension; risk is incomplete support or confusion with scalar half-data directives.
