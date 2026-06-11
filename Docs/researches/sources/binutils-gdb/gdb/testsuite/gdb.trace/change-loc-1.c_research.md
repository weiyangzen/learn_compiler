# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc-1.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc-1.c`
Purpose: primary object providing `func1` and `func` for tracepoint location-change tests. Important symbols: `func1`, `func`, `func4()`. Dependencies/role: includes `change-loc.h`, whose `func4` embeds the tracepoint label. Risks/study notes: local `y` is intentionally unused; the important effect is calling `func4` from one DSO/executable location.
