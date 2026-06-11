# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-slow-waitpid.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-slow-waitpid.c`
Purpose: attach fixture for slow thread-stop/waitpid behavior. Important symbols: global spin flag `go`, `perform_work`, `function`, `NUM_THREADS`; dependencies `pthread`, `assert`, `stdio`. Integration role: multiple threads plus main spin on shared state, maximizing simultaneous stop events. Risk: crude non-atomic spin intentionally relies on debugger interference rather than program-side completion.
