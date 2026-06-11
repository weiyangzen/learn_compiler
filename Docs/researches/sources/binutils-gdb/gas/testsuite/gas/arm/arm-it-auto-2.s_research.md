# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-auto-2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-auto-2.s`
Purpose: auto-IT generation regression. Important symbols/config: Thumb unified syntax, initial `subs`, four `stmge`, then `bgt`. Dependencies: assembler auto-insertion of IT blocks. Integration role: checks contiguous conditional instructions are grouped, but branch should not start a new IT block. Risks/study: comments explain intended grouping precisely.
