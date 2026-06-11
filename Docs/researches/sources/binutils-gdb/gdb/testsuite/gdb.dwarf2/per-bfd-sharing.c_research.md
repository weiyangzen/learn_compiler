# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/per-bfd-sharing.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/per-bfd-sharing.c`
Tiny program with local static `foo(int,int)` and `main` returning `foo(2,3)`. Its role is simply to produce a binary with a private helper and one CU, likely for tests about per-BFD type or symbol sharing rather than runtime semantics.
