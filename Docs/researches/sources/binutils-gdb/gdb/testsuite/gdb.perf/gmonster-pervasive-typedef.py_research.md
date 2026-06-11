# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-pervasive-typedef.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-pervasive-typedef.py`
Perf driver for `ptype call_use_my_int_1` across gmonster variants. It repeatedly selects each variant binary and measures the type-print command five times. Depends on `perftest.utils`. Integration role is isolating typedef-heavy debug-info lookup performance.
