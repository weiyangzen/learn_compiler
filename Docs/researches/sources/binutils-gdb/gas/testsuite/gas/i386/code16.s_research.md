# Research: sources/binutils-gdb/gas/testsuite/gas/i386/code16.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/code16.s`
Purpose: 16-bit parsing test for string ops, control/debug/test register moves, and `bswap`. It mixes AT&T and Intel syntax, including explicit segment-qualified `rep movsd/cmpsd`, to verify GAS understands 32-bit register names and mnemonics within `.code16`. Study note: this is about assembler mode semantics, not CPU execution validity.
