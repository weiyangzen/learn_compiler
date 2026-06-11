# Research: sources/bpf-next/fs/xfs/scrub/xfarray.c

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/xfarray.c`
- Purpose: fixed-size pageable record array built on `xfile`, with sparse-slot support and an optimized external sort.
- Important symbols: storage ops `xfarray_create`, `xfarray_load`, `xfarray_store`, `xfarray_unset`, `xfarray_store_anywhere`, `xfarray_load_next`, `xfarray_truncate`; sparse iteration core `xfarray_find_data` uses `SEEK_DATA` to avoid instantiating holes; sort path uses `xfarray_sortinfo_alloc`, `xfarray_isort`, `xfarray_foliosort`, median-of-nine `xfarray_qsort_pivot`, folio-aware scanning, and stack-based `xfarray_sort`.
- Dependencies: `xfile`, `scrub.h` relaxation helpers, kernel `sort()`, folio APIs, tracepoints.
- Integration role: generic backing container for large repair working sets where pinned kernel memory would be too expensive.
- Risks: all-zero records are reserved as “unset”, so callers cannot store a genuine zero record; sort logic is intricate and sensitive to record/page-boundary assumptions; array length is capped indirectly by `MAX_LFS_FILESIZE` and explicitly by `QSORT_MAX_RECS`.
- Study notes: the sort combines three optimizations worth remembering: in-folio direct sort, scratchpad heapsort for small ranges, and explicit-stack quicksort for larger ranges; `XFARRAY_SORT_KILLABLE` sets `relax.interruptible = false`, which is worth double-checking against the comment if behavior matters.
