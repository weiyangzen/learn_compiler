# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/pipe-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/pipe-reverse.c`
Wraps a `pipe(fds)` syscall between markers and exposes `fds` as globals initialized to `-1`. It is a minimal syscall-record target; risk is POSIX dependency only.
