# Research: sources/binutils-gdb/gnulib/import/malloca.h

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/malloca.h`
Public interface for safe stack/heap hybrid allocation. It defines `safe_alloca`, `malloca`, `nmalloca`, and `freea`, plus the alignment machinery (`sa_alignof`, `sa_alignment_max`) that underpins the tagged-pointer scheme used in `malloca.c`; `mmalloca` carries allocation/deallocation attributes. Study note: the hardcoded 4032-byte threshold is a stack-safety policy, not a platform query.
