# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/func-ptr.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/func-ptr.c`
Tests basic function-pointer typing and symbolization. Important symbols are `bar`, typedef `foo`, and global `foo *pbar = bar`; the file relies only on C function-pointer semantics and gives GDB a named global pointer to inspect. Risk/study note: the global initializer is the real point, not execution.
