# Research: sources/binutils-gdb/gas/testsuite/gas/i386/cmpccxadd-inval.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/cmpccxadd-inval.s`
Purpose: negative test for illegal `CMPccXADD` mnemonics and/or operand forms. The selected variants (`cmpbexadd`, `cmpbxadd`, `cmplexadd`, `cmplxadd`) exercise condition-code spelling and memory displacement edge cases to ensure rejection. Integration role is parser diagnostics, not encoding.
