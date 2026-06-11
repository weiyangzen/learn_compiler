# Research: sources/binutils-gdb/gprofng/src/Stats_data.h

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/Stats_data.h`
- Purpose: declares the small `Stats_data` API used to expose aggregated statistic rows for UI/report displays.
- Important symbols/config: `Stats_item` pairs a label with `TValue`; constructors support either immediate computation from `DataView` or an empty accumulator for `sum()`.
- Dependencies/integration: includes `vec.h` and `Exp_Layout.h`; forward-declares `DataView`; meant to sit above the generic table/data model.
- Risks/study notes: ownership conventions are implicit; `fetch()` returns by value while the backing store is a `Vector<Stats_item*>`, so callers get copies, not stable references.
