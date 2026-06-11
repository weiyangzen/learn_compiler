# Research: sources/binutils-gdb/gprof/gmon_out.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/gmon_out.h`
Purpose: defines the GNU “magic cookie” `gmon.out` header and tagged record IDs.

Important symbols: `GMON_MAGIC`, `GMON_VERSION`, `struct gmon_hdr`, and `GMON_Record_Tag` with histogram/call-graph/basic-block tags.

Dependencies/integration: consumed by `gmon_io.c` and histogram/basic-block/call-graph record readers/writers.

Risks/study notes: header is explicitly “without padding”; binary compatibility depends on writing the exact raw bytes.
