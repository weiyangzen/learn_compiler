# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_func.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_func.h`
Header containing a full external function definition `inc_func(int n)` that burns CPU in a loop. It is included directly into `endcases.c` to make the function’s physical source location a header rather than a `.c` file; the main study note is that it would create multiple external definitions if included in more than one translation unit.
