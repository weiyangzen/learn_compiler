# Research: sources/binutils-gdb/gnulib/import/malloca.c

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/malloca.c`
Implements heap-backed `mmalloca` plus `freea` for the “large allocation” path of `malloca`. With `HAVE_ALLOCA`, it encodes heap-vs-stack provenance in pointer alignment and a one-byte back-offset (`small_t`), using `sa_alignment_max` from the header; without `alloca`, it degenerates to `malloc`. The ABI contract is subtle: `freea` validates alignment and aborts on invalid pointers, so callers must only pass results from `malloca`/`mmalloca`.
