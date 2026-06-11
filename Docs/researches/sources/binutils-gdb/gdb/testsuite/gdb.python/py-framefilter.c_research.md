# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter.c`
Similar to the MI variant but uses `alloca` and includes extra locals/“elided frame” data in `func2`. It is tailored for frame-filter features like frame elision and custom argument/local presentation while keeping stack-allocated objects alive in-frame.
