# Research: sources/binutils-gdb/gdb/python/lib/gdb/function/caller_is.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/function/caller_is.py`
- Purpose: provides stack-inspection convenience functions `$_caller_is`, `$_caller_matches`, `$_any_caller_is`, and `$_any_caller_matches`.
- Important symbols/config: each walks `gdb.selected_frame().older()` a configurable number of frames; exact-match and regex variants differ only in comparison predicate.
- Dependencies/integration/risks: depends on selected-frame state and `.name()` values; negative `nframes` is rejected, but missing frame names are not specially handled, so regex/exact comparisons against `None` may surface through underlying APIs.
