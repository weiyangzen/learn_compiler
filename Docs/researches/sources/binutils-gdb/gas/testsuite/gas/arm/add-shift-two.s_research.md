# Research: sources/binutils-gdb/gas/testsuite/gas/arm/add-shift-two.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/add-shift-two.s`
Purpose: regression for shifted-register syntax on `add`. Important symbols/config: `.arch armv7-a`, unusual `add r5, r4, lsl r0` and normal four-operand shifted form. Dependencies: unified syntax parser and PR 20827 fix. Integration role: ensures two accepted shifted forms parse correctly. Risks/study: first line is the actual edge case.
