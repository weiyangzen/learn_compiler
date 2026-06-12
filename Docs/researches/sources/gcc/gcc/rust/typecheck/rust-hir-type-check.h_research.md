# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check.h

## Purpose
`rust-hir-type-check.h` declares the shared state and context objects that tie the Rust HIR type checker together. It defines function/impl/trait context wrappers, lifetime interning and resolution, deferred operator-overload state, and the central `TypeCheckContext` singleton API.

## Important APIs/Data Structures
- `TypeCheckContext` stores:
  - resolved TyTy types by `HirId`,
  - builtins,
  - return-type and loop-context stacks,
  - block-context stack,
  - trait references and associated impl metadata,
  - associated type mappings,
  - autoderef/cast adjustment mappings,
  - operator overload mappings,
  - variant-definition mappings,
  - unconstrained-check markers,
  - predicate cache,
  - query-in-progress sets,
  - deferred operator overloads,
  - variance analysis context.
- `TypeCheckContextItem` and `TypeCheckBlockContextItem` describe active function/impl/trait scopes.
- `Lifetime` is the interned lifetime token used across the HIR-to-TyTy boundary.
- `DeferredOpOverload` records operator-overload work that must be revisited after inference.
- `LifetimeResolver` and `LifetimeResolverGuard` manage nested lifetime scopes and early/late-bound region behavior.
- `TypeResolution` and `TraitQueryGuard` expose crate-level orchestration helpers.

## Control Flow
The header exposes a context-driven architecture:
- visitors resolve nodes and insert/look up types through `TypeCheckContext`;
- recursive/lazy resolution is guarded with `insert_query`, `query_completed`, and related trait-query methods to avoid infinite recursion;
- block/function/loop context stacks provide ambient information for `return`, `break`, associated type lookup, and `Self` resolution;
- lifetime resolution is stack-based, with guards pushing either a fresh resolver, an impl-block scope, or a late-bound binder scope.

## Dependencies
- HIR mapping types and path/trait reference infrastructure.
- TyTy core types, region types, autoderef adjustments, and variance analysis.
- Stacked-context helpers and system macros.

## Integration Points
Every type-check unit in this subset depends on this header. It is the shared storage layer behind expression typing, item typing, impl probing, trait matching, coercion/cast adjustment recording, and final inference-variable computation.

## Risks
- The singleton context is powerful but globally stateful; incorrect push/pop discipline on return, block, loop, or lifetime stacks can corrupt unrelated later resolutions.
- Many APIs expose raw pointers and mutable maps keyed by compiler ids, so lifecycle correctness depends on strong conventions rather than ownership types.
- Query-cycle handling is cooperative: callers must insert and clear query markers correctly or the lazy-resolution system will either recurse or spuriously fail.
- Lifetime resolver semantics are subtle, especially the distinction between item scope, body scope, and impl scope.

## Test/Build Signals
The sheer breadth of stored mappings is a build signal that this context underpins not just typing but later compilation adjustments and diagnostics. APIs for deferred operator overloads, autoderef mappings, and variance analysis imply tests can fail long after the original expression unless this context is populated correctly.
