# Research: sources/babeltrace/src/cpp-common/bt2/field-location.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/field-location.hpp`
- Purpose: immutable wrapper for `bt_field_location`, representing a named path rooted at a packet/event scope.
- Important symbols: `ConstFieldLocation`, `ConstFieldLocation::Scope`, `rootScope()`, `length()`, and indexed item access.
- Dependencies: `BorrowedObject`, `SharedObject`, `CStringView`, and the field-location C API.
- Integration role: used by field-class wrappers that reference other fields by location, such as dynamic-length arrays/blobs and selector-driven options/variants.
- Risks: borrowed-only, no iterator helper, and returned strings depend on the underlying lib object lifetime.
- Study notes: this type is simpler than `FieldPath`: it is scope + ordered string items, not a mixed item-kind traversal structure.
