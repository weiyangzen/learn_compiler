# Research: sources/gcc/gcc/rust/typecheck/rust-hir-trait-resolve.cc

## Purpose
This file resolves HIR traits into cached semantic trait objects and performs the deferred setup needed for trait items and impl-associated types.

## Important APIs/data structures
- `ResolveTraitItemToRef` visitor builds `TraitItemReference` objects with optional/default flags and inherited substitutions.
- `TraitResolver::resolve_path_to_trait(...)` uses the immutable name-resolution context plus mapping tables to prove that a path names a trait.
- `TraitResolver::resolve_trait(...)` builds the full `TraitReference`, including `Self`, generic substitutions, and super-trait predicates.
- `TraitItemReference::resolve_item(...)` handles trait item post-processing for associated types, const items, and default method bodies.
- `AssociatedImplTrait::setup_raw_associated_types()` and `setup_associated_types(...)` map impl-provided associated types onto trait placeholders.

## Control flow
- Trait resolution first checks the trait-reference cache, then guards against recursive queries with `TraitQueryGuard`.
- It resolves generic params, marks the implicit `Self` parameter specially, gathers super-trait predicates, injects self-bounds, resolves each trait item into a `TraitItemReference`, caches the completed `TraitReference`, and finally runs `on_resolved()`.
- Trait const items are checked by resolving their declared type and expression and coercing them together.
- Optional/default trait methods are type-checked after the trait object exists, with return-type context pushed around the method body.
- Associated-type setup for impls infers impl generic arguments, unifies impl predicate args against the requested bound, unifies the receiver with impl `Self`, and substitutes impl type aliases into the trait's placeholders.

## Dependencies
- Uses `TypeCheckExpr`, `SubstMapperInternal`, name resolution, mapping lookups, unification helpers, and the shared `TypeCheckContext`.

## Integration points
- This is the main producer of `TraitReference` objects later consumed by type bounds, method resolution, path probing, and dyn/object-safety logic.
- The associated-type setup path is critical for trait methods and projections that depend on impl-specific `type` aliases.

## Risks
- Recursive trait-resolution handling is complex and correctness-critical; failure here produces cycles or partially initialized trait objects.
- Associated-type placeholder mutation is global to the placeholder objects and must be reset carefully.
- Object-safety and associated-type logic intentionally simplify some Rust rules, so compatibility gaps can surface in advanced trait code.

## Test/build signals
- Strong signals include cycle diagnostics (`E0391`, `E0404`), correct default trait method checking, and correct associated-type substitution through impl blocks.
