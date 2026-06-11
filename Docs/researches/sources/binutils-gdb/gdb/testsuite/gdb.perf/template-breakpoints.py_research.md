# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/template-breakpoints.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/template-breakpoints.py`
Perftest driver that repeatedly creates and deletes a breakpoint at `template-breakpoints.cc:38`. Warm-up does this twice; test increases breakpoint count from 1 to 9. Depends on GDB Python breakpoints. Integration role is measuring line-spec resolution cost in large template instantiation sets.
