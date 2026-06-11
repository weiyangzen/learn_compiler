# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-2a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-2a.c`
Defines hidden TLS array `bar[10]`. Purpose is to back `@SIZE` testing for a non-exported TLS symbol. Integration is storage/visibility only. Study note: hidden TLS often enables local-exec style optimizations, though the source itself does not show them.
