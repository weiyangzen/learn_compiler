# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-sepdebug-shared.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-sepdebug-shared.c`
Purpose: shared-object definition side of the split-debug TLS test. Important symbols: `thread_local int var = 42`. Dependencies/role: provides the TLS symbol consumed by `tls-sepdebug-main.c`. Risks/study notes: no functions; all interest is in TLS symbol emission.
