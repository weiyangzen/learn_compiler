# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/staticthreads.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/staticthreads.c`
Purpose: small static-thread/TLS/semaphore test. Important symbols: global `semaphore`, optional `__thread int tlsvar`, `thread_function`, `tlsvar-is-set` print site, reduced stack size. Integration role: gives GDB a simple thread plus optional TLS value in both main and worker. Risk: `HAVE_TLS` and semaphore availability are configuration-dependent.
