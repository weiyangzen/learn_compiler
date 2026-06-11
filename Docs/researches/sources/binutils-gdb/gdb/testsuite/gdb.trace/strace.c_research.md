# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/strace.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/strace.c`
Purpose: userspace static tracepoint test using UST markers. Important symbols: `trace_mark(ust, bar, ...)`, `trace_mark(ust, bar2, ...)`, `end`. Dependencies/role: depends on `<ust/marker.h>`; emits two marker calls with different argument shapes for string/number capture. Risks/study notes: local filler variables ensure `main` and the marker are at distinct addresses.
