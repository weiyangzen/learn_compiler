# Research: sources/binutils-gdb/ld/testsuite/ld-arm/bf.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/bf.s`
Purpose: branch-future instruction test using `bf 2, bar`. Integration: relies on section placement comments (`.text` at `0x1000`, `.foo` far away) so linker must resolve or veneer the new ARMv8.1-M branch form correctly.
