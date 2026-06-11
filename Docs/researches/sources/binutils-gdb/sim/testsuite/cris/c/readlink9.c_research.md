# Research: sources/binutils-gdb/sim/testsuite/cris/c/readlink9.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink9.c`
Short-buffer truncation test for `/proc/42/exe`: uses compile-time macro `X="$pwd"` and expects `readlink` to return exactly `sizeof(buf)` with the prefix bytes copied. Risk/study note: this validates non-null-terminated partial results, not full pathname equality.
