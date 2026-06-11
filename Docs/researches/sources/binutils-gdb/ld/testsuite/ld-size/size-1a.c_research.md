# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-1a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-1a.c`
Defines hidden non-TLS array `bar[10]`. Purpose is to provide a symbol with non-default visibility for `@SIZE` tests. Integration is straightforward symbol definition. Risk/study: hidden visibility can change relocation relaxation and whether dynamic relocations are needed.
