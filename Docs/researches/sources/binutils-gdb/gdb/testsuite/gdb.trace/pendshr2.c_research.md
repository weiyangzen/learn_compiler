# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/pendshr2.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/pendshr2.c`
Purpose: second shared-object/provider of a pending fast tracepoint label, loaded later. Important symbols: `pendfunc2`, `FAST_TRACEPOINT_LABEL(set_point2)`. Dependencies/role: complements `pending.c` by making another traceable symbol appear only after `dlopen`. Risks/study notes: same intentionally empty body pattern.
