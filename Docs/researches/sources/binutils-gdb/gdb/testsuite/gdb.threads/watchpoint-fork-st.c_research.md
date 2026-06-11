# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-st.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-st.c`
Purpose: single-thread watchpoint/fork regression target. Important symbols: volatile `var`, `marker`, `forkoff`, `mark_exit`. Dependencies/role: simpler harness around the shared `forkoff` API from `watchpoint-fork.h`. Risks/study notes: sequence is intentionally linear: hit baseline watchpoint, fork, hit post-fork watchpoint, fork again, hit final watchpoint.
