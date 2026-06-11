# Research: sources/binutils-gdb/gprofng/src/FilterSet.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/FilterSet.h`
- Purpose: declaration for the container managing all numeric filters plus a single enable/disable switch.
- Important symbols: index macros for sample/thread/LWP/cpu filters (`*_FILTER_IDX`), `get_advanced_filter()`, `get_filter(int)`, `get_all_filters()`.
- Dependencies: `Vector`, `dbe_types.h`, forward declarations for `DbeView`, `Experiment`, `FilterNumeric`.
- Integration role: small state object attached to a view.
- Study notes: only four index macros are defined even though `FilterSet.cc` builds five filters.
