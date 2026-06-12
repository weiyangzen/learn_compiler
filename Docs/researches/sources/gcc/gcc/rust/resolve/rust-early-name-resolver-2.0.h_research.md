# Research: sources/gcc/gcc/rust/resolve/rust-early-name-resolver-2.0.h

## Purpose
This header declares `Resolver2_0::Early`, the early name-resolution pass responsible for imports, macros, textual macro scope, and pre-late pattern disambiguation.

## Important APIs/Data Structures
- `Early(NameResolutionContext&)`, `go(AST::Crate&)`, and `is_dirty()`.
- Visitor overrides for macro rules, blocks, modules, macro invocations, use declarations, use-tree lists, attributes, and identifier patterns.
- `ImportData`, `ImportPair`, and `ImportMappings` model unresolved and resolved imports across namespaces.
- Nested `TextualScope` stores stacked `unordered_map<string, NodeId>` tables for macro textual scoping.
- `macro_resolve_errors` and `ident_path_to_convert` accumulate pass outputs for later consumers.

## Control Flow
The class is designed to run after top-level collection. It resolves imports into `ImportMappings`, finalizes them into `NameResolutionContext`, records macro mappings during traversal, and remembers ambiguous identifier patterns for a later rewriting pass.

## Dependencies
The declarations depend on AST types, the default resolver, `NameResolutionContext`, `TopLevel`, `Rib` definitions, pattern helpers, and `optional.h`.

## Integration Points
`Early` is a bridge between `TopLevel`, macro expansion, import finalization, and `Late`. Its data structures are also intentionally shaped to work with the namespace-aware `NameResolutionContext` rather than the legacy resolver.

## Risks
The header exposes multiple move-heavy helpers such as `ImportData::definitions()` and stores mutable vectors in maps keyed by `NodeId`, so ownership discipline matters. Several comments note unfinished documentation and unresolved API naming.

## Test/Build Signals
This file is declaration-heavy but behaviorally important because it fixes the contract for the early pass. The lack of inline invariants beyond a few `rust_assert` calls in helpers means most confidence comes from the implementation and integration tests.
