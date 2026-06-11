# Research: sources/binutils-gdb/gprof/hertz.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/hertz.c`
Purpose: discovers the profiling clock frequency when not compile-time fixed.

Important symbols: `hertz()` tries `HERTZ`, then `setitimer`, then `sysconf(_SC_CLK_TCK)`, then DOS fallback `18`, else `HZ_WRONG`.

Dependencies/integration: used by `gmon_io.c` and histogram reporting/writing to interpret sample counts as time.

Risks/study notes: runtime `setitimer` probing is heuristic and platform-dependent; failure degrades to tick-based reporting.
