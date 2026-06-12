# Research: sources/gcc/gcc/rust/resolve/rust-name-resolution-context.h

## Purpose
This header defines the main state model for the new resolver. It combines persistent namespace stacks, binding-checking layers, canonical-path construction, path-resolution helpers, and the final usage-to-definition map.

## Important APIs/Data Structures
- Long design comment describing the split between `Early` and `Late` resolution and motivating the forever-stack approach.
- Pattern-binding support: `IdentifierMode`, `Binding`, `BindingSource`, and `BindingLayer`.
- Canonical-path support: `CanonicalPathRecord` base hierarchy and `CanonicalPathCtx`.
- `NameResolutionContext` itself, which owns `values`, `types`, `macros`, `labels`, `bindings`, `canonical_ctx`, `prelude`, and the `resolved_nodes` map.
- `ResolutionBuilder` and the templated `resolve_path(...)` overload family.

## Control Flow
Callers mutate the context by inserting names into namespace-specific stacks, entering scoped callbacks, and recording successful use-site mappings. Path resolution is funneled through `ResolutionBuilder`, which normalizes path source syntax, selects namespaces, optionally collects errors, and delegates actual lookup to the underlying `ForeverStack` instances.

## Dependencies
The header depends on `optional.h`, the new forever-stack and rib abstractions, HIR mappings, stacked binding contexts, item definitions, and the lightweight `Usage` and `Definition` wrappers.

## Integration Points
This is the central shared object passed through `TopLevel`, `Early`, and `Late`, then wrapped by `ImmutableNameResolutionContext` for later passes. It is the main new-resolver replacement for the older stack-based resolver APIs.

## Risks
The file still contains design TODOs, partial documentation, and an incomplete unification of label handling. Because it exposes many templates and inline helpers, behavior can drift subtly if one namespace path is updated without the others.

## Test/Build Signals
This header is heavily templated and therefore compiles into many users. Assertions are present in several inline helpers, but there are no local test hooks; correctness is established by broader resolver and type-checking coverage.
