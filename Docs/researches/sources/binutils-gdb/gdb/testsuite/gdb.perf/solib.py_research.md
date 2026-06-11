# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/solib.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/solib.py`
Perftest driver for solib load/unload handling. `SolibLoadUnload1` warms up with one load/unload pair, then repeatedly invokes inferior calls to `do_test_load`/`do_test_unload`, measuring one side while executing the other unmeasured; `SolibLoadUnload` runs both modes. Depends on GDB inferior-call support. Study note: `num = num / 2` yields floats in Python 3, which may format awkwardly or break `%d` expectations if not coerced elsewhere.
