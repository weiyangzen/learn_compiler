# Research: sources/bpftrace/src/ast/clone.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/clone.h`
Purpose: generic deep-clone helpers over AST nodes, variants, vectors, optionals, and selected value types. Important symbols: `Cloner<T>` specializations for `SizedType`, AST variant wrappers, `std::vector`, `std::variant`, `std::optional`, and node pointers via `ASTContext::clone_node`; top-level `clone(...)`. Dependencies/integration: underpins copy constructors across AST nodes and pass transformations. Risks/study notes: relies on every cloneable node exposing the `(ASTContext&, Location, const T&)` copy form; missing specialization or wrong ownership semantics will fail at compile time or produce shallow-copy bugs.
