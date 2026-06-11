# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/pieces-optimized-out.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/pieces-optimized-out.c`
Reference source for the previous `.S`, not meant to be compiled for the test. Important symbols are `struct str`, `foo`, `main`, local `s`, and `v`; the study point is how ordinary source constructs map to partially optimized-out DWARF pieces, while the committed assembly remains authoritative.
