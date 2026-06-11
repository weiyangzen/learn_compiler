# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-into-signal.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-into-signal.c`
Purpose: attach while a thread is inside signal handling. Important symbols: `action`, `func`, `raise(SIGALRM)`, optional `USE_THREADS`; dependencies `sigaction`, `pthread` when enabled. Integration role: intentionally re-raises `SIGALRM` and aborts if control escapes the expected signal path. Risk: signal semantics are platform-sensitive; handler uses `SA_RESTART` but no `SA_SIGINFO` despite three-arg form.
