# Research: sources/gcc/gcc/rust/typecheck/rust-hir-trait-resolve.h

## Purpose
This header declares the conversion layer from HIR trait syntax to `TraitReference` objects. It handles both resolving a trait path and resolving the internal trait items.

## Important APIs/data structures
- `ResolveTraitItemToRef` is a `HIRTraitItemVisitor` that converts one `HIR::TraitItem` into a `TraitItemReference`.
- `TraitResolver::Resolve(HIR::TypePath&)` resolves a trait path into a cached `TraitReference*`.
- `TraitResolver::Resolve(HIR::Trait&)` resolves a trait definition directly.
- `Lookup(...)` and `ResolveHirItem(...)` provide non-constructing lookup helpers.

## Control flow
- Trait-item resolution and whole-trait resolution are separate layers: item visitors build references, then `TraitResolver` assembles and caches the parent trait object.

## Dependencies
- Depends on `rust-hir-type-check-type.h` and `rust-hir-visitor.h`.

## Integration points
- Central dependency for trait-bound processing, path probing, method resolution, and associated-type setup.

## Risks
- Cached lookup versus full resolution must stay consistent with context state; callers rely on both behaviors.

## Test/build signals
- Signals include successful resolution of trait paths, correct caching, and correct conversion of trait items into associated function/const/type references.
