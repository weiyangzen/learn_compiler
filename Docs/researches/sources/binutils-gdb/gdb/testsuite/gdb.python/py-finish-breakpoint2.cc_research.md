# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint2.cc

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint2.cc`
C++ exception-focused finish-breakpoint target. It throws heap-allocated `int` pointers both directly and through a wrapper function, with comments marking where the finish breakpoint is set and where exception flow resumes; this is aimed at testing finish breakpoints when normal returns are bypassed by throws.
