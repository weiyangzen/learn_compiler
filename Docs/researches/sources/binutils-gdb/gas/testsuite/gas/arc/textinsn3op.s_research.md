# Research: sources/binutils-gdb/gas/testsuite/gas/arc/textinsn3op.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn3op.s`
Purpose: custom 3-op instruction full matrix. Important symbols/config: `.extInstruction myinsn ... SYNTAX_3OP`, standard register/immediate/condition/flag combinations. Dependencies: custom instruction plumbing with generic 3-op parser. Integration role: regression for extensibility over the richest syntax class. Risks/study: effectively mirrors built-in ALU coverage.
