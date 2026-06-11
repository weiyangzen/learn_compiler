# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-sepdebug-main.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-sepdebug-main.c`
Purpose: main executable for split-debug TLS testing using C11 `thread_local`. Important symbols: `extern thread_local int var`, `pthread_testcancel`, return `var`. Dependencies/role: depends on `tls-sepdebug-shared.c`; also forces pthread linkage. Risks/study notes: requires C11 or later, as the comment notes.
