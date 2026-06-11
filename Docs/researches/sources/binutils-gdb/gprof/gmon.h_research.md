# Research: sources/binutils-gdb/gprof/gmon.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/gmon.h`
Purpose: format/constants header for classic BSD-style `gmon.out` profiling data.

Important symbols: header-size macros for 32/64-bit BSD variants, `GMONVERSION`, `HISTCOUNTER`, `HISTFRACTION`, `HASHFRACTION`, `ARCDENSITY`, `MINARCS`, `struct tostruct`, and rounding macros.

Dependencies/integration: used by `gmon_io.c` when reading/writing old BSD formats.

Risks/study notes: some size decisions key off host compiler macros (`__alpha__`, `__osf__`), which the file itself notes is problematic for cross `gprof`.
