# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/measure.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/measure.py`
Core measurement framework. `Measure` coordinates GC suppression and multiple `Measurement` objects; concrete measurements record `perf_counter`, `process_time`, wall time, and `/proc/<pid>/status` `VmSize`. Depends on Python `gc`, `time`, `os`, and Linux `/proc` for memory numbers. Risk/study: `MeasurementVmSize` is Linux-specific and `index(key)` will raise if `/proc/.../status` format changes unexpectedly.
