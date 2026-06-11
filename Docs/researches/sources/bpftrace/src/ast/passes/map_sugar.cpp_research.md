# Research: sources/bpftrace/src/ast/passes/map_sugar.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/map_sugar.cpp`
- Purpose: normalizes sugared map syntax: default scalar key insertion, alias rewrites, assignment-call rewrites (`@x = count()`), and `is_scalar()` folding.
- Important symbols: `getAssignRewriteFuncs()`, `getRawMapArgFuncs()`, `MapDefaultKey`, `MapFunctionAliases`, `MapAssignmentCall`, `MapAssignmentCheck`, `MapScalarCheck`.
- Dependencies/integration: uses `MacroRegistry` to expand `__deprecated_delete`, returns `MapMetadata`, and runs after macro expansion and before resource/type consumers that need consistent map forms.
- Risks/study notes: the pass is intentionally multi-phase because map scalar-vs-indexed consistency must be inferred before rewriting `typeof`; raw-map functions exempt first-arg desugaring; inconsistent scalar/indexed usage is recorded in metadata rather than reported immediately, so downstream pruning can remove dead-code cases first.
