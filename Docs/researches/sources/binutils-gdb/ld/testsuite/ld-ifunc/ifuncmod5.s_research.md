# Research: sources/binutils-gdb/ld/testsuite/ld-ifunc/ifuncmod5.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifuncmod5.s`
Purpose: handcrafted build-attributes note ranges over symbols `foo`, `foo_hidden`, `foo_protected`, plus visibility directives and data `global`. It tests ld’s handling of build-attribute notes that reference IFUNC-like or special-visibility symbols, though the emitted symbols themselves are ordinary functions here.
