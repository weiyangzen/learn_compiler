# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/entry_misalign2.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/entry_misalign2.s`
Purpose: misalignment test with `.begin no-transform` to disable assembler rewriting. Important symbols: `nop.n`, `entry a5,16`, `mov.n a4,a5`, `.end no-transform`. Dependencies/integration: isolates raw instruction placement without relaxation/transform help. Risks/study: useful for distinguishing frontend transform logic from backend encoding rules.
