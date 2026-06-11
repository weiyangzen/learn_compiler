# Research: sources/bpftrace/src/ast/passes/types/type_resolver.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/passes/types/type_resolver.h`
- Purpose: defines the type-variable model and pass interface used by the type resolver.
- Important symbols: `ScopedVariable`, `TypeVariable` (`Node* | ScopedVariable | std::string`), `ScopedVariableHash`, `TypeVariableHash`, `ResolvedTypes`, `get_map_value_name()`, `get_map_key_name()`, `CreateTypeResolverPass()`.
- Dependencies: depends on AST `Node`, `SizedType`, and pass-manager state plumbing.
- Integration role: this header explains how the solver can type not only AST nodes but also scoped scratch variables and separate map key/value slots.
- Risks: map key/value identity is string-based (`ident + "__key"/"__val"`), so naming convention consistency is ABI-like within the typing pipeline.
