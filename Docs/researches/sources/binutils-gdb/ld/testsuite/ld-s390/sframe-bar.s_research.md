# Research: sources/binutils-gdb/ld/testsuite/ld-s390/sframe-bar.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/sframe-bar.s`
Purpose: s390 function with real control flow and CFI, used for SFrame generation/merging tests. `bar` saves registers, allocates a frame, conditionally calls `foo@PLT`, then tears down the frame. Integration role: produces nontrivial unwind state transitions for SFrame consumers. Risk: CFI directives and exact frame offsets are the test surface.
