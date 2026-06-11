# Research: sources/binutils-gdb/gprofng/src/gmon_out.h

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon_out.h`
Defines the modern gmon file header and record tag ABI. `GMON_MAGIC`, `GMON_VERSION`, raw `struct gmon_hdr`, and `GMON_Record_Tag` (`TIME_HIST`, `CG_ARC`, `BB_COUNT`) are what `gmon_out_read` matches on disk. Integration role is pure format/schema definition; the raw struct layout matters because `gmon_io.cc` reads it directly with `fread`.
