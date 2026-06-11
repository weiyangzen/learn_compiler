# Research: sources/binutils-gdb/gas/testsuite/gas/i386/cdr.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/cdr.s`
Purpose: tests `.insn` support for control/debug register move encodings in 32-bit mode. Important symbols are raw opcodes `0x0f20`..`0x0f23` with `%cr3` and `%db3`, used in both directions with memory operands. Integration role is generic instruction-constructor coverage rather than mnemonic parsing.
