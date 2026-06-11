# Research: sources/binutils-gdb/gprofng/src/IOActivity.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/IOActivity.cc`
- Purpose: computes histogram data for I/O activity grouped by file, virtual FD, or callstack.
- Main flow:
  - `compute_metrics()` selects/caches aggregation mode, creates/fills `Hist_data`, sorts, and computes min/max.
  - `computeData()` scans `DATA_IOTRACE` packets, updates per-FD `FileData` from each experiment’s `fDataMap`, aggregates totals, and optionally folds multiple FDs into per-file objects using `HashMap<char*, FileData*>`.
  - `computeCallStack()` groups I/O by stack id from `getStack(viewMode, ioPkts, i)`.
- Important metrics: read/write bytes/count/time, other count/time, error count/time. Time values are converted from `hrtime_t` to seconds by dividing by `NANOSEC`.
- Dependencies: `DbeView`, `DbeSession`, `Experiment`, `MetricList`, `FileData`, `DefaultMap`, event property enums from `data_pckts.h`.
- Integration role: I/O-specific producer feeding generic histogram UI/export code.
- Risks:
  - `reset()` mutates per-experiment `FileData` objects in-place via `init()`, so callers depend on shared object reuse.
  - file aggregation uses filename string keys; path normalization semantics depend entirely on upstream `FileData`.
  - callstack mode ignores `vFd <= 0`, which excludes some pseudo-descriptors by design.
