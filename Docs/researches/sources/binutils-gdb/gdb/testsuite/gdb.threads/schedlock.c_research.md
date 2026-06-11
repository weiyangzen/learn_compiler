# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/schedlock.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/schedlock.c`
Purpose: core scheduling-lock test where main and worker run identical tight loops. Important symbols: `args`, `some_function`, `call_function`, `MAYBE_CALL_SOME_FUNCTION`, `thread_function`; dependency `usleep` to make step-over visible. Integration role: one-line loop body is used for `step`/`next` scheduler-locking scenarios. Risk: intentionally infinite and sensitive to compiler optimization, partially mitigated by `volatile`/function call path.
