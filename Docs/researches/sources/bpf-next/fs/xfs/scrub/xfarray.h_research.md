# Research: sources/bpf-next/fs/xfs/scrub/xfarray.h

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/xfarray.h`
- Purpose: public API and structure definitions for `xfarray` plus sort metadata/tunables.
- Important symbols: `struct xfarray` fields (`nr`, `max_nr`, `unset_slots`, `obj_size`, `obj_size_log`); cursor helpers and iteration macros; `xfarray_load_sparse`, `xfarray_append`, `xfarray_iter`; sort constants `XFARRAY_ISORT_NR` and `XFARRAY_QSORT_PIVOT_NR`; `struct xfarray_sortinfo` including its documented trailing-memory layout.
- Dependencies: `xchk_relax` from scrub core and `cmp_func_t` for sort callbacks.
- Integration role: exposes the fixed-record storage abstraction to the rest of scrub/repair without exposing `xfile` internals everywhere.
- Risks: the trailing scratch-layout contract in `struct xfarray_sortinfo` is comment-defined and tightly coupled to `xfarray.c`; callers must remember that cursor initialization is `0`, not a negative sentinel.
- Study notes: the API intentionally separates dense direct loads from sparse iteration, because sparse arrays may contain holes that should be skipped rather than materialized.
