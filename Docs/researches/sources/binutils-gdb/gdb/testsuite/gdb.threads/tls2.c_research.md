# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls2.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls2.c`
Purpose: second compilation unit for `tls.c` TLS cross-reference checks. Important symbols: external `a_thread_local`, defined `file2_thread_local`, `function_referencing_a_thread_local`. Dependencies/role: ensures both directions of cross-CU TLS references exist. Risks/study notes: functions are no-op self-assignments whose only purpose is symbol/reference materialization.
