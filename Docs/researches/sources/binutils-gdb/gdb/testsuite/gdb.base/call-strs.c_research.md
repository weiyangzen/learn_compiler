# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/call-strs.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-strs.c`
Purpose: inferior-call testcase for many string arguments and returned strings. Important symbols are `buf`, `bigbuf`, `str_func`, `str_func1`, and `link_malloc`; study note is that concatenation into `bigbuf` gives a deterministic result GDB can verify after a call.
