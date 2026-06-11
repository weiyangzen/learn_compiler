# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/solib-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/solib-reverse.c`
Shared-library reverse-debug test using `shr1`/`shr2` from `shr.h`, with warm-up calls to force PLT resolution before the actual test region. The comments make clear the goal is to avoid stepping into the dynamic loader during later reverse stepping.
