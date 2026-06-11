# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-func-2a.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-func-2a.S`
Purpose: provider variant where helper functions return addresses with direct `leaq` instead of GOT, and a GNU property note is emitted. Integration role is testing how protected-function addresses behave with direct local references plus property metadata. Study note: this contrasts with `1a.s`’s GOT-based helpers.
