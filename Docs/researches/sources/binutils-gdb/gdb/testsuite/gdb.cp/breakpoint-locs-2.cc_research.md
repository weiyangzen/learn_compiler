# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-locs-2.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-locs-2.cc`
Secondary TU for breakpoint-location tests. It includes `breakpoint-locs.h`, defines `N1::bar()` calling inline `C1::baz()`, and exports `N1_bar()` as a C-style wrapper. Integration role is generating multiple breakpoint locations across TUs for the same inlined body. Risk is inline expansion differences.
