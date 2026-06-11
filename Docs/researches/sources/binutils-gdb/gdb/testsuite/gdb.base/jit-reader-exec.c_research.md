# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/jit-reader-exec.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/jit-reader-exec.c`
Standalone program using `jit-reader-simple-jit.c` that immediately `execl`s `PROGRAM`. Integration role is testing JIT reader handling across `exec`, with compile-time dependency `PROGRAM`; risk is that failure to exec yields exit code `99`.
