# Research: sources/binutils-gdb/gnulib/import/realloc.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/realloc.c`
Purpose: glibc-compatible `rpl_realloc` that treats `NULL` like `malloc`, frees on size 0, rejects oversize requests via `xalloc_oversized`, and normalizes `ENOMEM` on non-POSIX malloc platforms. Dependencies are `malloc/free/realloc`, `errno`, and `"xalloc-oversized.h"`. Integration role: allocator-semantic normalization; study note: it intentionally undefines `realloc` so the real system function is called underneath.
