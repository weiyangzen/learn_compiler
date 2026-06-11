# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/implref-struct.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/implref-struct.c`
Provides two initialized globals `s1` and `s2` of `struct S { int a,b,c; }`, plus `main_label`. It supplies structured storage for tests that synthesize or inspect references to struct values; risk is none, but the dual instances make it easy for a debugger-side test to compare object identity and field access.
