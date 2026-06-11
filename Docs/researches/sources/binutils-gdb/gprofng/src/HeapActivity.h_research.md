# Research: sources/binutils-gdb/gprofng/src/HeapActivity.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/HeapActivity.h`
- Purpose: declaration of heap histogram aggregator.
- Important state: vectors for active heap objects and callstack-grouped objects, total object, callstack map, cached `Hist_data` for `ALL`, and owning `DbeView`.
- Public API: constructor, destructor/reset, `compute_metrics`.
- Dependencies: `Hist_data`, `Metric`, `HeapData`, `DefaultMap`, `dbe_types.h`.
- Study notes: only callstack mode is visible here; no file/process breakdown analogous to `IOActivity`.
