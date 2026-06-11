# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/actions-changed.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/actions-changed.c`
Purpose: straightforward tracepoint-actions target with repeated calls to `subr`, `subr2`, and `end`. Important symbols: `subr`, `subr2`, `end`, sequential call pattern in `main`. Dependencies/role: gives the trace tests multiple similar sites where actions can be changed mid-run. Risks/study notes: computation is intentionally trivial; only call ordering matters.
