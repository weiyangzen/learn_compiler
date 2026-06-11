# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-null-lookup.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-null-lookup.py`
Perf test for failed symbol lookup. `NullLookup` iterates over named binary variants, selects the file, runs to `main`, expands symtabs once, repeatedly flushes symbol cache, and measures `p symbol_not_found`. Depends on `perftest.utils` helpers. Study focus is negative-path symbol resolution cost.
