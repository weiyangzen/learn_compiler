# Research: sources/binutils-gdb/gprofng/src/DataObject.cc

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/DataObject.cc`
- Purpose: implements `DataObject`, the hierarchy node used to represent profiled data objects, structure fields, and placeholder/error objects.
- Important symbols: `get_addr()` synthesizes sortable pseudo-addresses from IDs/offsets; `get_offset_mark()` and `get_offset_name()` derive structure-layout annotations; `set_dobjname()` builds canonical display names based on parent/special buckets; `find_dbeEA()` maintains a sorted per-object `DbeEA` list by effective address.
- Dependencies: `DbeSession` for special singleton objects and hash-table updates, `Histable` base behavior, `util` allocation helpers, and `dbe_structs` types.
- Integration role: provides the object identity/name/address semantics that `DataSpace` and histogram/report code aggregate over.
- Risks: naming mutators replace `name`/auxiliary strings without obvious cleanup of any previous `name`; pseudo-address encoding is intentionally synthetic and the comment already notes ordering/collision caveats; `find_dbeEA()` assumes the vector remains sorted.
- Study notes: the special parents `<Scalars>` and `<Unknown>` affect naming and addressing rules, so many behaviors are category-specific rather than generic tree logic.
