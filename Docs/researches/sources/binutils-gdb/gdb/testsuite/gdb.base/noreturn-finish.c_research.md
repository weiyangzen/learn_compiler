# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/noreturn-finish.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/noreturn-finish.c`
Defines `noreturn_func()` marked `__attribute__((noreturn))` that calls `abort()`, and `main` calls it. Integration role is `finish` handling across noreturn functions; risk is intentional abort.
