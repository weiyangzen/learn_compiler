# Research: sources/binutils-gdb/gnulib/import/m4/stat.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/stat.m4`
Purpose: decide whether `stat`/`fstat` need replacement, especially for trailing-slash handling and Solaris nanosecond issues. Important symbols: `gl_FUNC_STAT`, `REPLACE_STAT`, `REPLACE_FSTAT`, `REPLACE_FUNC_STAT_FILE`, `gl_PREREQ_STAT`, `gl_PREREQ_STAT_W32`. Dependencies: `AC_CANONICAL_HOST`, `gl_SYS_STAT_H_DEFAULTS`, `lstat`, runtime slash tests, optional `sdkddkver.h` on mingw. Integration role: one of the key filesystem portability gates for path-based APIs and generated `<sys/stat.h>`. Risks: mingw is partly documented as broken but not automatically replaced in one timezone-related case; Solaris gets `REPLACE_FSTAT` for negative `tv_nsec`. Study notes: the file is careful to separate `stat("file/")` bugs from other stat-related portability concerns.
