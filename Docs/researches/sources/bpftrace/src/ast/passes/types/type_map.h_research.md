# Research: sources/bpftrace/src/ast/passes/types/type_map.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/passes/types/type_map.h`
- Purpose: immutable-ish lookup wrapper for resolved AST types, exposed as pass state `"resolved-types"`.
- Important symbols: `TypeMap`, `type(Node*)`, `type(const Expression&)`, `map_key_type()`, `map_value_type()`, `find_map_*()`, and private `none_type()` fallback.
- Dependencies: built on `ResolvedTypes` from `type_resolver.h`; uses `get_map_key_name()` / `get_map_value_name()` naming convention to address map key/value pseudo-variables.
- Integration role: downstream passes can query node, map key, and map value types without handling the raw `variant`-keyed map.
- Risks: missing entries silently return `CreateNone()`; callers that do not distinguish `none` from real types may mask resolution failures.
