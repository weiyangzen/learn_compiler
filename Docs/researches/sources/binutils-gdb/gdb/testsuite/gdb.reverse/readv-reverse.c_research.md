# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/readv-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/readv-reverse.c`
Uses `pipe`, `write`, and `readv` with a deliberately permuted `iovec` array so four bytes land out of order in `buf`. This gives reverse execution a visible multi-buffer syscall side effect; dependency is POSIX `readv`.
