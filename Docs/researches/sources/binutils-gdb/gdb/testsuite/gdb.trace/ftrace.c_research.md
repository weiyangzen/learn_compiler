# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/ftrace.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/ftrace.c`
Purpose: basic fast tracepoint target with repeated calls through `marker`. Important symbols: `globvar`, `FAST_TRACEPOINT_LABEL(set_point)`, inline asm label `four_byter`. Dependencies/role: `trace-common.h`; the extra asm emits a known-width instruction so tests can try shorter fast tracepoint encodings at a stable address. Risks/study notes: the architecture-specific asm is only emitted for i386 in this file.
