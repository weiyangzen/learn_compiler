# Research: sources/binutils-gdb/gprofng/src/DataObject.h

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/DataObject.h`
- Purpose: declares the `DataObject` abstraction and exported placeholder-name strings used across dataspace reporting.
- Important symbols: public fields `size`, `offset`, `parent`, `scope`, `master`; helpers for typed/instance names; `UNSPECIFIED_ID`; lookup/mutation helpers like `set_dobjname()`, `get_offset_name()`, and `find_dbeEA()`.
- Dependencies: `dbe_structs.h` and `Histable.h`; exposes `Vector<DbeEA*>` only internally.
- Integration role: shared data model for dataspace metrics, layout views, and master/child aggregation.
- Risks: most state is public and mutable, so callers can bypass invariants; ownership and lifetime rules for strings/parents/masters are implicit.
- Study notes: `get_unannotated_name()` preserves a raw object name separate from user-facing names prefixed by special buckets.
