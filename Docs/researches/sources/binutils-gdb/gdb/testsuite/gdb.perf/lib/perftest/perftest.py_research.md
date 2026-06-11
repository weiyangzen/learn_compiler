# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/perftest.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/perftest.py`
Framework-level testcase abstractions. `TestCase` provides `warm_up`, `execute_test`, and `run`; `TestCaseWithBasicMeasurements` wires in four standard measurements via `SingleStatisticResultFactory`. Depends on sibling modules `reporter`, `testresult`, and `measure`. Integration role is the base API all perf scripts subclass.
