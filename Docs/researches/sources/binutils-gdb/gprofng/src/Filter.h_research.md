# Research: sources/binutils-gdb/gprofng/src/Filter.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/Filter.h`
- Purpose: declares `FilterNumeric`, a reusable numeric-range filter object.
- Important fields: `items` as sorted `RangePair*` list, `first/last` bounds, `nselected/nitems`, `cmd`/`name` display metadata, and public `prop_name` used by advanced filter generation.
- Public API: range setup, pattern/status retrieval, pattern parsing, membership test, and accessors for filter command/name/count.
- Dependencies: forward-declared `Experiment`; uses `Vector` and `data_pckts.h` integer types.
- Integration role: instantiated by `FilterSet` for built-in dimensions such as sample/thread/LWP/cpu/gcevent.
- Study notes: `items == NULL` means “all”; empty `Vector` means “none”. That sentinel distinction is critical to downstream logic.
