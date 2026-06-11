# Research: sources/binutils-gdb/gas/testsuite/gas/arm/blx-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/blx-bad.s`
Purpose: negative BLX/local-state-switch encoding test. Important symbols/config: ARM label `ARM`, Thumb `THUMB`, multiple `blx ARM`, and raw `.inst` patterns. Dependencies: BLX relocation/encoding validation and disassembler handling of bad encodings. Integration role: checks assembler rejects or properly treats invalid state-switch forms. Risks/study: raw instructions likely probe decoder edge cases.
