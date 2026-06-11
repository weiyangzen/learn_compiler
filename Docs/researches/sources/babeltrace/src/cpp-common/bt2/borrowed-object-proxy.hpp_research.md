# Research: sources/babeltrace/src/cpp-common/bt2/borrowed-object-proxy.hpp

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/cpp-common/bt2/borrowed-object-proxy.hpp`
- Purpose: tiny proxy enabling `operator->()` on temporary borrowed wrapper objects.
- Important symbols/configuration: `BorrowedObjectProxy<ObjT>` stores an `ObjT` by value, constructed from `ObjT::LibObjPtr`, and returns its address from both const and non-const `operator->`.
- Dependencies/integration: used by iterator and likely by other proxy-returning wrapper APIs.
- Risks/study notes: proxy lifetime is temporary-expression-bound, so callers must not persist the returned raw wrapper pointer.
