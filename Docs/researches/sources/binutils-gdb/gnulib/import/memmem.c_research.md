# Research: sources/binutils-gdb/gnulib/import/memmem.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/memmem.c`
Purpose: first-occurrence search for a byte sequence inside raw memory, delegating the core search to the Two-Way string-search templates in `"str-two-way.h"`. Key configuration is `RETURN_TYPE`, `AVAILABLE`, and `LONG_NEEDLE_THRESHOLD`; it depends on `memchr` for short-needle narrowing and `__builtin_expect` for hot/cold branching. Integration role: gnulib replacement `memmem`; risks/study notes: correctness hinges on the imported template, and performance/behavior split sharply between short and long needles.
