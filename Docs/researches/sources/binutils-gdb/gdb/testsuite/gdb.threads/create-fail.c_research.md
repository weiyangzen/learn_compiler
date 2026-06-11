# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/create-fail.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/create-fail.c`
Purpose: provoke `pthread_create` failure after exhausting affinity variants, then wait for transient clone cleanup. Important symbols: `count_tasks`, arrays `attr`/`thr` sized by `CPU_SETSIZE`, `pthread_attr_setaffinity_np`; dependencies `/proc/<pid>/task`, GNU affinity APIs. Integration role: exercises failure-path thread events and solib timing around canceled newborn threads. Risks: Linux-specific `/proc`, affinity API dependence, and unusual expectation that failing `pthread_create` may still spawn/cancel a thread.
