# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/fullpath-expand-func.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/fullpath-expand-func.c`
Defines empty helper `func(void)` used by a companion file. It exists only to put a symbol in a separate translation unit so GDB can exercise full-path expansion across files; risk is only that aggressive optimization/inlining could collapse the symbol if build flags changed.
