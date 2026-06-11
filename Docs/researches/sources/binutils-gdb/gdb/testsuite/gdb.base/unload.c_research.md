# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/unload.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unload.c`
Purpose: dynamic unload/reload test across two different shared libraries expected to reuse an address range. It abstracts loader APIs for Windows/POSIX, loads `SHLIB_NAME`, resolves and calls `shrfunc1`, closes it, then loads `SHLIB_NAME2`, resolves/calls `shrfunc2`, and closes again, with comments marking post-close states. Study note: breakpoint and solib bookkeeping across address reuse is the real target.
