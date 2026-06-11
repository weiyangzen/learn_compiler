# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/fstatat-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/fstatat-reverse.c`
Wraps `open("/", O_PATH)` and `fstatat(fd, ".", &buf, 0)` between `marker1`/`marker2`. It is a syscall-recording target; dependency on Linux-specific `O_PATH` and `fstatat` semantics is the main portability risk.
