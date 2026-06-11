# Research: sources/binutils-gdb/ld/testsuite/ld-sh/textrel2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/textrel2.s`
Companion SH object defining hidden function `g`. Its sole role is to resolve `g` for `textrel1.s` while preserving hidden-visibility semantics. Integration is symbol binding/visibility in text relocation tests. Study note: `g` being hidden prevents interposition and affects relocation choice.
