# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-path.cc

## Purpose
`rust-hir-type-check-path.cc` implements expression-path typing for `TypeCheckExpr`. It resolves ordinary and qualified paths, handles lang items and enum variants, applies generic substitutions, probes impls/trait bounds for later segments, and records usage-to-definition mappings in the name-resolution context.

## Important APIs/Data Structures
- `TypeCheckExpr::visit(HIR::PathInExpression&)` handles normal expression paths.
- `TypeCheckExpr::visit(HIR::QualifiedPathInExpression&)` handles `<T as Trait>::Item` style expression paths.
- `resolve_root_path(...)` resolves the initial simple path segments via name-resolution mappings and query-based type lookup.
- `resolve_segments(...)` performs method/associated-item style probing through `PathProbeType::Probe`.
- Supporting types include `TyTy::BaseType`, `TyTy::TypeBoundPredicate`, `HIR::PathExprSegment`, `AssociatedImplTrait`, and `TyTy::SubstitutionArgumentMappings`.

## Control Flow
For qualified paths, the resolver first resolves the receiver type, then either:
- directly continues segment resolution if there is no `as Trait` clause, or
- resolves the trait, checks the bound is satisfied, finds the associated item from the bound, optionally binds it to a concrete impl item, applies explicit generic arguments, and then continues through any remaining path segments.

For ordinary paths, the resolver special-cases lang items, including enum variants, then falls back to `resolve_root_path`. Root resolution walks segments from left to right, skipping module/crate path prefixes, mapping AST node ids to HIR ids, querying types lazily, attaching enum variant definitions, and applying inferred or explicit substitutions as soon as a segment names a generic item.

`resolve_segments` then probes the previous segment type for matching impl or trait candidates. It reports ambiguity, handles enum candidates, impl candidates, and trait candidates differently, and when an associated impl block is involved it resolves the impl self type with inference, unifies it against the receiver, sets up associated types from the matching trait predicate, and finally applies segment generics or inferred substitutions. At the end it records the final definition mapping for later stages and stores the resulting type in `infered`.

## Dependencies
- Diagnostics and mapping support from `rust-diagnostics.h`, `rust-hir-map.h`, and immutable name resolution.
- Type resolution from `rust-hir-type-check-type.h` and item resolution from `rust-hir-type-check-item.h`.
- Trait resolution and type-bound support from `rust-hir-trait-resolve.h` and `rust-hir-type-bounds.h`.
- Substitution support from `rust-substitution-mapper.h`.
- Probing support from `rust-hir-path-probe.h`.
- Unification/coercion helpers from `rust-type-util.h`.

## Integration Points
This file is the bridge between earlier name resolution and later expression typing. Statement checking, pattern checking, struct expressions, and most expression forms depend on path types being correctly resolved here. It also feeds variant-definition mappings and name-usage mappings back into `TypeCheckContext` and `Resolver2_0`.

## Risks
- Root resolution intentionally returns partial progress when later segments should be handled by impl probing; that split is subtle and easy to break.
- Associated impl selection can be ambiguous, especially with inference vars and trait-provided extensions; error quality depends on probe ordering and ambiguity reporting.
- The code mixes lazy querying, substitution inference, and impl-bound setup; a mistake in any one step can produce either wrong types or false ambiguity errors far from the original segment.
- Several comments mark unresolved design questions around generic support and query behavior, indicating known complexity rather than settled implementation.

## Test/Build Signals
The file emits Rust-style diagnostics such as `E0425` and uses `ReportMultipleCandidateError`, which implies it is exercised by name lookup, associated item, and ambiguity tests. Comments discuss slice indexing and default integral/float inference behavior indirectly through associated impl handling in sibling utilities, showing this code participates in realistic trait-driven path resolution scenarios.
