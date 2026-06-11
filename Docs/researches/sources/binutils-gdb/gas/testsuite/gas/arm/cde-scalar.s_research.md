# Research: sources/binutils-gdb/gas/testsuite/gas/arm/cde-scalar.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/cde-scalar.s`
Purpose: exhaustive scalar CDE instruction coverage. Important symbols/config: `cx1/cx1d/cx2/cx2d/cx3/cx3d` and accumulator variants, use of `APSR_nzcv`, many immediate patterns, IT-block accumulator cases. Dependencies: CDE scalar parser, special APSR operand handling, coprocessor numbering. Integration role: main acceptance corpus for scalar CDE syntax. Risks/study: comments document encoding-field intent; they are the study notes.
