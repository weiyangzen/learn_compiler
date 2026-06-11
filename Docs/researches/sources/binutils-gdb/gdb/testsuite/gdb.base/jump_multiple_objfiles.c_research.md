# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/jump_multiple_objfiles.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/jump_multiple_objfiles.c`
Main TU for the multi-objfile jump test. It calls external `foo(1)` then header-static `bar(n)` directly; integration role is making identical `bar` bodies appear in multiple object files.
