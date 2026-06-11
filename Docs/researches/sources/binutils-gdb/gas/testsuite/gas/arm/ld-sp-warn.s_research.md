# Research: sources/binutils-gdb/gas/testsuite/gas/arm/ld-sp-warn.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/ld-sp-warn.s`
Purpose: warnings for loading into `sp` with problematic addressing. Important symbols/config: Thumb unified `ldr sp,[...]!`, post-index, plain load, and `ldrsb sp,...`. Dependencies: constrained-unpredictable warning logic for SP destinations. Integration role: ensures assembler warns on dubious SP loads but not neighboring legal forms. Risks/study: compare legal `ldr r1,...` line.
