# Research: sources/binutils-gdb/gdb/testsuite/gdb.server/no-thread-db.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.server/no-thread-db.c`
Purpose: tiny TLS-bearing inferior for tests that run without thread_db support. Important symbol is `__thread int foo`; `main` assigns it and returns it. Integration role: gives GDB a TLS access point plus a comment anchor `after tls assignment`; risk is toolchain/target dependence around TLS emission.
