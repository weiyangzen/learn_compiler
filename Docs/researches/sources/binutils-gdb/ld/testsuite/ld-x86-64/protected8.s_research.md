# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/protected8.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/protected8.s`
Purpose: protected data `foo = 1`; `bar` loads it directly via RIP-relative addressing, and the file emits NO_COPY_ON_PROTECTED GNU property note. Integration role is testing interaction between protected-data direct access and no-copy-on-protected property. Study note: property metadata is as important as the load.
