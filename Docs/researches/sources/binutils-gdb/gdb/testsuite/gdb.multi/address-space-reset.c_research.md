# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/address-space-reset.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/address-space-reset.c`
Multi-thread target for address-space reset scenarios. Worker thread clears `spin` then sleeps forever; `main` waits for that handoff, hits `breakpoint_1`, assigns `a = 42`, hits `breakpoint_2`, then would block on `pthread_join`. Depends on pthreads, `sleep`, and `alarm`. Risk/study: synchronization is intentionally crude but sufficient for debugger sequencing.
