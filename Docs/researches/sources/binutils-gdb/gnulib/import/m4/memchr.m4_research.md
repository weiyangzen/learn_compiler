# Research: sources/binutils-gdb/gnulib/import/m4/memchr.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/memchr.m4`
Purpose: detect broken `memchr` implementations, especially out-of-bounds reads and signed-char bugs. Important symbols: `gl_FUNC_MEMCHR`, `REPLACE_MEMCHR`, `gl_cv_func_memchr_works`. Dependencies: `gl_FUNC_MMAP_ANON`, `sys/mman.h`, `mprotect`, `gl_STRING_H_DEFAULTS`. Integration role: selects gnulib’s safer `memchr` when fence-page tests or Android signedness behavior fail. Risks: runtime page-protection tests are skipped/guessed on some targets; correctness depends on `mprotect`/anonymous mapping support for strongest detection. Study notes: the fence-page strategy specifically checks zero-length access and over-read-after-match bugs that are otherwise hard to catch.
