# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-3b.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-3b.c`
Variant using `static char bar[10]` and local alias `bar@SIZE`; it also exposes `bar_p = bar` to keep the actual object live. This checks whether `@SIZE` works for file-local symbols. Integration is static-scope symbol handling. Study note: `bar_p` prevents the object from being entirely optimized away in some toolchains.
