# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-select-file.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-select-file.py`
Perf driver for file-selection cost. `_doit` clears the selected file with `file` then selects a new binary; `execute_test` measures that per variant. Depends on `perftest.utils`. Study note: captures symbol/index loading overhead independent of execution.
