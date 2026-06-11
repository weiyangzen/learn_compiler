# Research: sources/binutils-gdb/gnulib/import/m4/fstat.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/fstat.m4`
Purpose: marks `fstat` for replacement on known-bad platforms or when gnulib directory-fd emulation requires bookkeeping. Important outputs are `REPLACE_FSTAT`; dependencies are host canonicalization, sys/stat defaults, and optional `gl_TEST_FCHDIR` state. Integration role: ensures `lib/fstat.c` or `stat-w32.c` participates when timestamps or directory opens are unreliable. Risks/study notes: logic is intentionally narrow and depends on upstream `gl_cv_func_open_directory_works` from `fchdir.m4`.
