# Research: sources/binutils-gdb/gprofng/src/HeapActivity.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/HeapActivity.cc`
- Purpose: computes histogram data for heap activity, currently for `HEAPCALLSTACK`.
- Main flow:
  - `compute_metrics()` caches `ALL`-mode results, ensures callstack aggregation exists, materializes `Hist_data`, fills totals, row values, sorts, and computes min/max.
  - `computeCallStack()` scans filtered heap packets (`DATA_HEAPSZ`, `DATA_HEAP`), groups allocation/leak data by stack id, and tracks peak memory usage metadata on the total object.
- Important metrics handled: allocation bytes/count and leak bytes/count.
- Dependencies: `DbeView`, `DbeSession`, `Experiment`, `MetricList`, `Hist_data`, `HeapData`, event property constants (`PROP_HSIZE`, `PROP_HTYPE`, `PROP_HLEAKED`, etc.).
- Integration role: heap-specific producer feeding generic histogram rendering.
- Risks: stateful object with multiple caches; `FREE`/`MUNMAP` update peak-memory metadata using last `hData` in scope if non-null, which is subtle; comment notes a known 2x event-processing cost.
