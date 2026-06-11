# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/return.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return.c`
Purpose: minimal `return` command fixture covering `void`, `int`, and `double` returns. `func1`, `func2`, `func3`, globals `tmp2/tmp3`, and printed milestones give stable stop points; dependency is just `stdio.h`. Risk/study note: simple structure makes it useful for checking GDB-side value injection rather than program logic.
