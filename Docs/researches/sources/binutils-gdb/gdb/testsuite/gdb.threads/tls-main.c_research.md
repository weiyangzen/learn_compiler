# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-main.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-main.c`
Purpose: main-side half of a TLS cross-object test. Important symbols: `__thread int i_tls = 2`, external `foo()`, comment that `foo` should return `2`, not `1`. Dependencies/role: depends on another compilation unit providing `foo`; validates that the current module’s TLS symbol is resolved, not the shared object’s similarly named one. Risks/study notes: `result` is incremented only to keep code live; it is not returned.
