# Research: sources/binutils-gdb/gprof/hist.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/hist.h`
Purpose: public histogram data model and operations.

Important symbols: `struct histogram`, globals for histogram storage and scale, and APIs for read/write/assignment/checking/clipping.

Dependencies/integration: shared by `gmon_io`, `corefile`, and arch-specific call scanning.

Risks/study notes: `sample` is stored as `int *` in memory though file bins are 16-bit `UNIT`s; callers should not assume on-disk width.
