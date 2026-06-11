# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-bad-1.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-bad-1.s`
Purpose: massive negative corpus for bad mnemonics, unit qualifiers, register classes, immediates, packet syntax, predicates, memory operands, and operand counts across the C6x ISA. It intentionally mixes many instruction families so parser, semantic checker, and architecture validator all get coverage. Main risk is diagnostic drift: a parser change can alter which error is reported first, so this file is sensitive to front-end error-ordering as much as correctness.
