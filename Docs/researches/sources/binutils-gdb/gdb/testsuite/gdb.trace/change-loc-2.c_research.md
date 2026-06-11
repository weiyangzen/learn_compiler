# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc-2.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc-2.c`
Purpose: secondary shared-object side for location-change tests. Important symbols: `func2` calling `func4()`. Dependencies/role: loaded dynamically so the same tracepoint label can appear in code that enters after `dlopen`. Risks/study notes: all logic is in the dynamic loading relationship, not function body complexity.
