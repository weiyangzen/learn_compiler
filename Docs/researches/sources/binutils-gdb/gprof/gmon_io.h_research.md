# Research: sources/binutils-gdb/gprof/gmon_io.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/gmon_io.h`
Purpose: public declarations for `gmon.out` I/O state and helpers.

Important symbols: `INPUT_HISTOGRAM`, `INPUT_CALL_GRAPH`, `INPUT_BB_COUNTS`, global state flags, scalar/VMA read-write helpers, and top-level read/write functions.

Dependencies/integration: included by histogram/core/profile orchestration code.

Risks/study notes: the API is global-state-driven through `core_bfd`; callers must ensure `core_init` happened first.
