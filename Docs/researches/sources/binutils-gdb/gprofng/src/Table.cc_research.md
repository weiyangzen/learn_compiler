# Research: sources/binutils-gdb/gprofng/src/Table.cc

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/Table.cc`
- Purpose: implements gprofng’s generic columnar packet store and view layer: typed `Data` columns, `DataDescriptor` schemas/storage, and `DataView` sorting/filtering/searching.
- Important symbols/config: concrete `Data*` subclasses cover `INT32/UINT32/INT64/UINT64/STRING/DOUBLE/OBJECT`; `PropDescr` and `FieldDescr` describe logical properties and on-disk fields; `DataDescriptor` owns packet columns and unique-value sets; `DataView` maintains an index for filter/sort order and supports binary search by sorted dimensions.
- Dependencies/integration: central dependency hub for many higher layers (`Sample`, filters, UI/query code); uses `Vector`, `FilterExp`, `Datum`, i18n, and allocation helpers; this is effectively the profiler’s in-memory relational core.
- Risks/study notes: lots of manual allocation and ownership of returned strings; `assert_level` can intentionally bypass some “should not happen” asserts; `DataView::checkUpdate()` returns `updated=false` in the filtered path even when new rows are appended, so sorted filtered views may not re-sort after growth; many compare/fetch functions silently return default values on type misuse.
