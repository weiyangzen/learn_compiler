# Research: sources/babeltrace/src/cpp-common/bt2/field-path.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/field-path.hpp`
- Purpose: immutable wrapper for `bt_field_path` and its heterogeneous path items.
- Important symbols: `FieldPathItemType`, `ConstFieldPathItem`, `ConstIndexFieldPathItem`, `FieldPathScope` via `WISE_ENUM_CLASS`, and `ConstFieldPath` with iterator support.
- Dependencies: `BorrowedObject`, `BorrowedObjectIterator`, `SharedObject`, `wise_enum`, and the field-path C API.
- Integration role: used by schema types that need structural references to other fields, especially selector and length relationships in `field-class.hpp`.
- Risks: callers must check item type before `asIndex()`. Macro-generated enum machinery adds a vendor dependency and some indirection when reading the code.
- Study notes: `CurrentArrayElement` and `CurrentOptionContent` are the interesting cases; they indicate this path format is for semantic traversal, not just a list of names.
