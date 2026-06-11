# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/type-opaque-main.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/type-opaque-main.c`
Purpose: executable side of opaque-type resolution tests. It forward-declares opaque struct/union types, defines empty and differently filled versions for others, then creates volatile pointers of each kind and returns the sum of their cast addresses. Study note: the mismatch between main and library type knowledge is deliberate to test cross-object type completion.
