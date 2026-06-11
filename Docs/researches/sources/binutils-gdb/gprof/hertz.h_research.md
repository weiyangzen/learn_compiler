# Research: sources/binutils-gdb/gprof/hertz.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/hertz.h`
Purpose: small interface for clock-frequency discovery.

Important symbols: `HZ_WRONG` sentinel and `hertz()` prototype.

Dependencies/integration: included by `gprof.c` and `gmon_io.c`.

Risks/study notes: none beyond the sentinel semantics driving fallback behavior elsewhere.
