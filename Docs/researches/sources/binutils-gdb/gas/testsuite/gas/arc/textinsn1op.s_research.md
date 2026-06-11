# Research: sources/binutils-gdb/gas/testsuite/gas/arc/textinsn1op.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn1op.s`
Purpose: custom instruction definition for NOP and 1-op syntaxes. Important symbols/config: `.extInstruction noop` and `myinsn`, then register, small/large immediate, symbol, and `@pcl` uses. Dependencies: extensible opcode parser plus relocation acceptance on custom instructions. Integration role: verifies custom 1-op syntax participates in normal operand parsing. Risks/study: `noop` confirms zero-operand custom mnemonics too.
