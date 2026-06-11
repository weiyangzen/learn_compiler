# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/large-frame-2.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/large-frame-2.c`
Defines noinline `func(void)` with a large local array `int a[4096]`, passes it to `blah`, and returns `0`. Integration role is generating a noticeably large frame for unwind/location tests.
