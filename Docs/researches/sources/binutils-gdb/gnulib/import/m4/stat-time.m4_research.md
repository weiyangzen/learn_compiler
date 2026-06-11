# Research: sources/binutils-gdb/gnulib/import/m4/stat-time.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/stat-time.m4`
Purpose: detect the shape of timestamp fields in `struct stat`, including birthtime support. Important symbols: `gl_STAT_TIME`, `gl_STAT_BIRTHTIME`, `TYPEOF_STRUCT_STAT_ST_ATIM_IS_STRUCT_TIMESPEC`, and membership probes for `st_atim`, `st_atimespec`, `st_atimensec`, `st_birthtimespec`, `st_birthtim`, etc. Dependencies: `gl_USE_SYSTEM_EXTENSIONS`, `<sys/stat.h>`, optional `<sys/time.h>`. Integration role: enables portable extraction of nanosecond timestamps and creation/birth times in gnulib stat wrappers. Risks: member availability is highly platform- and feature-macro-sensitive. Study notes: this file is a field-layout inventory, not a function check.
