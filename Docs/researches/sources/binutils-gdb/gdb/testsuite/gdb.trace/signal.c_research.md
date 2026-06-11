# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/signal.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/signal.c`
Purpose: signal-delivery trace target with nested/self-directed `SIGABRT`s. Important symbols: static `counter`, `handler`, `iterations`, `start(pid)`, `SA_NODEFER`. Dependencies/role: installs a reentrant signal handler and sends signals both before and during the traced region. Risks/study notes: `SA_NODEFER` is deliberate so the handler can be re-entered; useful for testing async event tracing.
