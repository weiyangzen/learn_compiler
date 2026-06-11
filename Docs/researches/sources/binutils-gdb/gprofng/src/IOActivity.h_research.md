# Research: sources/binutils-gdb/gprofng/src/IOActivity.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/IOActivity.h`
- Purpose: declaration of I/O histogram aggregator.
- Important state: separate vectors for file/vfd/callstack groupings, total object, filename hash, stack/vfd maps, cached `Hist_data` for `ALL`, and owning `DbeView`.
- Public API: constructor, destructor/reset, `compute_metrics`.
- Dependencies: `Hist_data`, `Metric`, `FileData`, `DefaultMap`, `dbe_types.h`.
- Study notes: cache ownership is split; comment says `hist_data_*_all` are deleted by `DbeView`, not by `IOActivity`.
