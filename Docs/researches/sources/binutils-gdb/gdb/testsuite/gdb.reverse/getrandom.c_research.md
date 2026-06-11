# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/getrandom.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/getrandom.c`
Exercises `getrandom` on a subrange of `buf`, leaving sentinels at `buf[0]` and `buf[5]` to show which bytes changed. It is a syscall-record/reverse target with Linux dependency on `<sys/random.h>` and nondeterministic payload contents.
