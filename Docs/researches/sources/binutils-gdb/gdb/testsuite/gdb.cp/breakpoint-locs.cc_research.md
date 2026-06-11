# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-locs.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-locs.cc`
Primary driver for breakpoint-location tests: defines `N1::foo()` calling `C1::baz()`, then `main` calls `N1::foo()` and external `N1_bar()`. Together with the header, this creates multiple call sites to the same always-inline static method. Study focus is how GDB reports and resolves multi-location breakpoints.
