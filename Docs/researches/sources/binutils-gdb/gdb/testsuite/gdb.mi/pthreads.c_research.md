# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/pthreads.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/pthreads.c`
Generic pthread MI target copied from thread tests. Key symbols are `routine` with sleep-retry logic, marker `done_making_threads`, `create_thread`, and `main` creating five detached-by-logic threads before printing twice. Depends on `pthread`, `sleep`, and `stdio`. Integration role is stable multi-thread enumeration and stop behavior, not thread correctness.
