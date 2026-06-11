# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-enable-disable.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-enable-disable.c`
Purpose: repeated execution over two fast tracepoint sites and a plain breakpoint site to test enable/disable transitions. Important symbols: `break_here`, labels `point_a` and `point_b`, loop to `100`. Dependencies/role: deterministic repetition gives the harness many chances to toggle tracepoints during execution. Risks/study notes: the interesting state is entirely in debugger-side enabling.
