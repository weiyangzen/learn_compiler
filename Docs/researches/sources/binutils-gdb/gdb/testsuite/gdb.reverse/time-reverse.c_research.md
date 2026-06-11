# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/time-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/time-reverse.c`
Calls `time` (or raw `syscall(SYS_time, ...)` when `USE_SYSCALL` is defined) once before recording to resolve PLT, resets `time_global`, then brackets the recorded call with `marker1`/`marker2`. The macro-controlled call path is the main configuration point.
