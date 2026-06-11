# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/nostdlib.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/nostdlib.c`
Custom entry-point test without standard startup. `_start` calls `marker()`, and `marker` is empty; integration role is debugging a freestanding/no-libc style binary with a non-`main` entry.
