# Research: sources/binutils-gdb/gas/testsuite/gas/arm/immed.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/immed.s`
Purpose: constant-expression folding test for immediates without relocations. Important symbols/config: arithmetic like `(. - bar - 8)` in `mov/ldr`, mask `& 0xff`, large `.space`. Dependencies: expression evaluator and immediate-range folding. Integration role: ensures assembler resolves purely local expressions directly. Risks/study: comments explicitly say no relocations should be needed.
