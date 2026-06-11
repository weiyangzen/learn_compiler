# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/schedlock-thread-exit.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/schedlock-thread-exit.c`
Purpose: schedule-locking regression around thread exit/join churn. Important symbols: `nthreads=10`, trivial `thread_func`, loops of create/join with asserts. Integration role: rapid thread turnover without extra work isolates debugger scheduling behavior. Risk is low.
