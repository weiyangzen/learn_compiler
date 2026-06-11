# Research: sources/binutils-gdb/ld/testsuite/ld-plugin/lto-8b.c

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-8b.c`
`foo(char)` calls hidden/const `bar()` and sets `i = c` in both branches, then calls `baz(i)`. Purpose is optimization across hidden const external decl.
