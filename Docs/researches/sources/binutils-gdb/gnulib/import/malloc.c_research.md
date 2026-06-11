# Research: sources/binutils-gdb/gnulib/import/malloc.c

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/malloc.c`
Implements `rpl_malloc`, a glibc-compatible replacement that never passes zero to the real allocator and normalizes `errno`. It uses `xalloc_oversized` to reject overflow-sized requests, forces `ENOMEM` on overflow or, on non-POSIX malloc platforms, on null return. Integration role is a replacement symbol selected by configure; the behavioral contract is specifically about zero-size and `errno` semantics.
