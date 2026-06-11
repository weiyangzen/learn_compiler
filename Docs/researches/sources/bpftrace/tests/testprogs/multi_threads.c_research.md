# Research: sources/bpftrace/tests/testprogs/multi_threads.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/multi_threads.c`
Purpose: creates nested threads with stable names and a probeable `stub()`, inside a forked child so process name is predictable. Integration role: supports `comm`/`pcomm` and thread ancestry tests. Risk: thread naming uses `pthread_setname_np`, so platform scope is Linux/glibc-ish.
