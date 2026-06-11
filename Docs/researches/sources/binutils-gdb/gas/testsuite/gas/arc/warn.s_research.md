# Research: sources/binutils-gdb/gas/testsuite/gas/arc/warn.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/warn.s`
Purpose: ARC-specific warning/error behavior test around delay slots and flags. Important symbols/config: `b.d foo`, `j.d foo` with expected flag mismatch on later line. Dependencies: delayed-control-flow validation and warning machinery. Integration role: ensures assembler surfaces misuse of `.d`/delay-slot forms. Risks/study: line order matters because following instruction fills slot.
