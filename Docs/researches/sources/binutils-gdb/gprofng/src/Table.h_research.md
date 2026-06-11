# Research: sources/binutils-gdb/gprofng/src/Table.h

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/Table.h`
- Purpose: declares the schema/type/property model and the `DataDescriptor`/`DataView` APIs that power packet storage, sorting, filtering, and lookup.
- Important symbols/config: `VType_type`, `ProfData_type`, and the large `Prop_type` enum define the global type/property namespace; `Datum` is the generic tagged value carrier; `DataView::Relation` supports `<, <=, ==, >=, >` searches over sorted dimensions.
- Dependencies/integration: includes `vec.h`, `Map2D.h`, and `dbe_structs.h`; many collector/parser/reporting components share these enums and accessors as the stable data contract.
- Risks/study notes: `Prop_type` is very broad and cross-subsystem, so ID stability matters; reference-copy `DataDescriptor` instances alias master storage, making lifetime/order important; `MAX_SORT_DIMENSIONS` is fixed at 10.
