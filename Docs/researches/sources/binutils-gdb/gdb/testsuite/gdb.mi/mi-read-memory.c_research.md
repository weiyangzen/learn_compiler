# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-read-memory.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-read-memory.c`
Memory-layout fixture with `bytes[256]`, `shorts[256]`, and `initialize()` filling both arrays deterministically. It gives MI read-memory commands predictable scalar and multi-byte content; the notable study point is that the loop uses `sizeof(bytes)` as the bound for both arrays, which is valid here because both lengths match.
