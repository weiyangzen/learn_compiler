# Research: sources/binutils-gdb/gas/testsuite/gas/arm/inst-po-3.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/inst-po-3.s`
Purpose: `.inst` in Thumb with IT-pattern raw encodings and interleaved data. Important symbols/config: comments decode expected IT/mov sequence, `.word 0x1234`, `.inst 0xbf0b + 1, ...`. Dependencies: raw instruction emission, IT auto-recognition, and data/code mapping. Integration role: regression for `.inst`-produced conditional sequences. Risks/study: comments describe intended decoded instructions.
