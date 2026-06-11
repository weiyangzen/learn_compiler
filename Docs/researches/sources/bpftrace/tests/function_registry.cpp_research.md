# Research: sources/bpftrace/tests/function_registry.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/function_registry.cpp`
- Purpose: unit-tests `FunctionRegistry` lookup, overload resolution, duplicate handling, namespacing, and emitted diagnostics.
- Important symbols: `TestFunctionRegistryPopulated` fixture preloads builtin/script/external functions; helper `test()` overloads validate either returned `Function*` or error text. Coverage includes integer widening, `string -> int8*` compatibility, tuple matching, nominal struct matching, and origin precedence.
- Dependencies: `functions.h`, `struct.h`, `ast::ASTContext`/`ast::Call` for diagnostic anchoring, `SizedType` factories like `CreateInt32()`, `CreateTuple()`, `CreateCStruct()`.
- Integration role: acts as an executable spec for frontend call binding rules before later semantic/codegen stages rely on a resolved function.
- Risks/study notes: integer compatibility is policy-heavy and encoded as a matrix here; struct arguments are treated nominally, not layout-compatible; tests assert diagnostic substrings, so wording/format changes are API-visible to the test suite.
