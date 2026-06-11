# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/tocnovar.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocnovar.s`
Function `_start` loads `x@toc(2)` where `x` is a TOC entry defined as an object in `.toc`. Purpose is TOC optimization when referenced symbol is itself in `.toc`, not backing another variable.
