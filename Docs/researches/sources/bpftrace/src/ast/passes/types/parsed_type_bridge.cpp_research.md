# Research: sources/bpftrace/src/ast/passes/types/parsed_type_bridge.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/types/parsed_type_bridge.cpp`
- Purpose: converts between parsed AST type syntax (`ParsedType`) and internal `SizedType`.
- Important symbols: `parsed_type_to_sized_type()`, `sized_type_to_parsed_type()`.
- Dependencies/integration: depends on builtin type lookup, array normalization, and AST node construction; used by cast creation and other typed rewrites.
- Risks/study notes: unresolved identifiers default to C struct types on parse->sized conversion; some rich type categories (string/buffer/inet) round-trip through identifier-plus-array syntax conventions.
