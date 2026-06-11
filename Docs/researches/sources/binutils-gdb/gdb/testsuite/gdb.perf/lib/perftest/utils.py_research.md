# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/utils.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/utils.py`
Utility helpers wrapping GDB Python commands. Important functions are `safe_execute`, `select_file`, `runto`, `runto_main`, and `run_n_times`; `select_file`/`runto` explicitly disable confirmation. Depends on `gdb`. Study note: helpers intentionally ignore many GDB errors to keep perf loops running.
