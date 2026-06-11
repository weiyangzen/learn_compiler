# Research: sources/binutils-gdb/gas/testsuite/gas/s390/zarch-machine.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-machine.s`
Purpose: regression for `.machine push/pop` scoping around allowed opcodes. Symbols/config: `foo`; default `ag`, pushed `z10` block allowing `asi`, then popped block with `agf`. Dependencies/integration: machine-state stack and opcode gating. Risks/study: concise configuration integration test.
