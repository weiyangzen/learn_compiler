# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/copyreloc-lib.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/copyreloc-lib.c`
Tiny shared-library side defining global `a_glob = 2`. Purpose is to provide a copy-relocation candidate for the main executable test. Integration is with `copyreloc-main.S`. Study note: value `2` is the runtime check sentinel.
