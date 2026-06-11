# Research: sources/binutils-gdb/gprofng/src/Hist_data.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/Hist_data.h`
- Purpose: declarations for histogram rows (`HistItem`), histogram container (`Hist_data`), and callstack presentation structure (`CStack_data`).
- Important API:
  - build/query: `append_hist_item`, `find_hist_item`, `fetch`, `size`
  - ordering/statistics: `sort`, `resort`, `compute_minmax`, `set_threshold`, `above_threshold`
  - rendering: `get_value`, `print_row`, `print_content`, `print_label`, `get_histmetrics`
  - selection export: `get_object_indices`
- Important enums: `Mode` (`ALL`, `SELF`, `LAYOUT`, etc.), `Sort_order`, `Sort_type`, `Hist_status`.
- Dependencies: `MetricList`, `Histable`, `HashMap`, `Map`, `DerivedMetrics`.
- Integration role: shared output format for `IOActivity`, `HeapActivity`, path-tree views, source/disassembly, and more.
- Study notes: `viewowned` documents inconsistent ownership conventions across the codebase; that is an explicit maintenance hazard.
