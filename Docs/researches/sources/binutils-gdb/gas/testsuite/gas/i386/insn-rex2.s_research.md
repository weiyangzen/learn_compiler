# Research: sources/binutils-gdb/gas/testsuite/gas/i386/insn-rex2.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/insn-rex2.s`
Purpose: focused `.insn` test for `{rex2}` pseudo-prefix and high-numbered registers including `%r16`. Important symbols/config: label `insn_rex2`, opcode families `0x0f01`, `0x0f38`, `0x0f39`, `0x0f3a`; integration role: validates encoding selection for REX2/APX-like forms; risks/study notes: compare explicit `{rex2}` usage with implicit `%r16` forcing in the final block.
