# Research: sources/babeltrace/src/cpp-common/bt2/optional-borrowed-object.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/optional-borrowed-object.hpp`
- Purpose: nullable borrowed-wrapper container with pointer-sized storage and optional-like API.
- Important symbols: `OptionalBorrowedObject<ObjT>`, `object()`, `operator*`, `operator->`, `hasObject()`, `reset()`, conversion constructors from other wrappers/optional wrappers.
- Dependencies/integration: foundational utility used throughout the wrapper layer for nullable borrowed returns.
- Risks/study notes: two assignment templates appear malformed: `template <typename OtherObjT> OptionalBorrowedObject& operator=(const ObjT obj)` and `template <typename OtherObjT> OptionalBorrowedObject& operator=(const OptionalBorrowedObject<ObjT> optObj)` use non-deduced `OtherObjT` and the wrong parameter types, so the intended cross-type assignments likely do not work. Also, the `hasObject()` doc comment contradicts the implementation; code returns true when a pointer exists.
