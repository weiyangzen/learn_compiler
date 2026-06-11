# Research: sources/babeltrace/src/cpp-common/bt2/borrowed-object.hpp

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/cpp-common/bt2/borrowed-object.hpp`
- Purpose: abstract base wrapper for non-owning libbabeltrace2 object pointers in the C++ API.
- Important symbols/configuration: template `BorrowedObject<LibObjT>`, const-converting copy/assignment guarded by `_assignableFromConst`, identity helpers `hash()`/`isSame()`, and raw access through `libObjPtr()`.
- Dependencies/integration: depends on `common/assert.h`; foundational for essentially all borrowed bt2 wrapper types.
- Risks: no nullable state and no refcount management; misuse after underlying object destruction is entirely on the caller/owning context.
- Study notes: the compile-time const-conversion rule mirrors C pointer qualification rules and prevents stripping constness through wrapper assignment.
