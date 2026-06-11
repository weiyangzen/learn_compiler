# Research: sources/binutils-gdb/gdb/testsuite/gdb.ada/info_types.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/info_types.c`
Purpose: simple typed C program for `info types`-style inspection. Important symbols: typedef `new_integer_type`, `do_something(int *)`, and `main` with local `toto`; dependencies are standard C only. Integration/risk/study: useful for testing typedef discovery and type-name retention through a call; risk is minimal because runtime behavior is trivial.
