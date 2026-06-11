# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/opr-symbol.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-symbol.s`
Purpose: broad symbol-operand regression across much of the S12Z instruction set. Symbols/config: defines `sym1/sym2`, then uses them in moves, ALU ops, inc/dec/clr/com/neg, loads/stores, jumps/calls, bit branches, multiply/divide families, bitfield ops, and more. Dependencies/integration: symbol resolution, relocation typing, and operand-kind dispatch across many mnemonics. Risks/study: one of the most important S12Z integration files because it touches many relocation-sensitive paths.
