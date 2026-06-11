# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/patch.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/patch.c`
Contains initialized global `extern_global = 1` specifically so it lives in writable data instead of `.bss`, and trivial `main`. Integration role is patching/modifying inferior data in place.
