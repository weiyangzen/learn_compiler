# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-ptype-string.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-ptype-string.py`
Perf driver measuring `ptype hello` when symtabs are fully expanded. It selects each variant, runs to `main`, calls `mt expand-symtabs`, then measures two `ptype hello` calls per sample with symbol cache flushes in between. Depends on `perftest.utils`. Study focus is cost of searching expanded symtabs before indexes.
