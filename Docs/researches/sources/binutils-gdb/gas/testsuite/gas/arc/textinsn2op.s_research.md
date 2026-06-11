# Research: sources/binutils-gdb/gas/testsuite/gas/arc/textinsn2op.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn2op.s`
Purpose: custom 2-op instruction coverage. Important symbols/config: `.extInstruction myinsn ... SYNTAX_2OP`, then reg/immediate/symbol and `.f` forms. Dependencies: custom opcode plumbing into generic 2-op parser. Integration role: demonstrates extension instructions inherit standard operand-class behavior. Risks/study: mirrors many built-in opcode tests.
