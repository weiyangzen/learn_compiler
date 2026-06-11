# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-auto-3.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-auto-3.s`
Purpose: auto-IT generation across section boundaries. Important symbols/config: conditional `addeq` in `.text.one`, `.data`, then another `addeq` in `.text.two`. Dependencies: IT state reset on section change. Integration role: prevents assembler from spanning auto-IT blocks across non-code sections. Risks/study: section switches are the real test.
