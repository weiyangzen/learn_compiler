# Research: sources/babeltrace/src/cpp-common/bt2/shared-object.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/shared-object.hpp`
- Purpose: generic refcount-owning wrapper for borrowed-object wrappers, analogous to a small intrusive smart pointer.
- Important symbols: `SharedObject<ObjT, LibObjT, RefFuncsT>`, factories `createWithoutRef()` and `createWithRef()`, copy/move/generic cross-type conversions, `reset()`, `release()`.
- Dependencies/integration: relies on `OptionalBorrowedObject` plus per-type `RefFuncsT`; this is the ownership backbone used across messages, trace IR, plugins, query executors, and iterators.
- Risks/study notes: correctness depends on pairing the right `RefFuncsT` with the wrapped lib type. `release()` intentionally transfers the owned reference without decrementing; after move/reset/release, dereference operators are unsafe. Cross-type copy/move only works when the wrapped borrowed wrapper types are constructible from each other and share the same refcount funcs.
