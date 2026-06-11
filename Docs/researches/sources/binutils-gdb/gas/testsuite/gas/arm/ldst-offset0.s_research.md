# Research: sources/binutils-gdb/gas/testsuite/gas/arm/ldst-offset0.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldst-offset0.s`
Purpose: zero-offset normalization test for load/store syntax. Important symbols/config: many `#-0`, `#1-1`, omitted offsets, writeback/post-index forms, `ldrbt/strbt`, `ldc/stc`, and repeated literal loads. Dependencies: expression folding and canonicalization of zero offsets. Integration role: ensures assembler treats algebraic zero consistently across families. Risks/study: rich parser-edge file.
