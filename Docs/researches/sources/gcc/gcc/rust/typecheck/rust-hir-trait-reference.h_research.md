# Research: sources/gcc/gcc/rust/typecheck/rust-hir-trait-reference.h

## Purpose
This header defines the resolved in-memory representation of a trait and its items. It is the main abstraction used after raw HIR traits have been converted into type-checker-friendly objects.

## Important APIs/data structures
- `TraitItemReference` wraps one associated function/const/type, stores its identifier, optional/default status, original HIR node, inherited substitutions, implicit `Self`, and resolution helpers.
- `TraitReference` owns the resolved trait HIR pointer, item list, super-trait predicates, and trait substitution parameters.
- `AssociatedImplTrait` represents one impl block attached to a trait predicate and can materialize associated types for that impl/self pairing.

## Control flow
- Trait items are constructed first, then `on_resolved()` lets them run deferred type resolution once the parent trait is safely registered.
- `TraitReference` provides lookup paths by name and item kind, recursion through super traits, associated-type reset hooks, object-safety checks, and bound-satisfaction tests.
- `AssociatedImplTrait` provides a separate phase for setting raw or substituted associated types on trait placeholders.

## Dependencies
- Depends on `rust-hir-full.h` and `rust-tyty-visitor.h`, plus forward references to `TypeCheckContext`.

## Integration points
- Consumed by trait resolution, path probing, method resolution, type-bound probing, and associated-type projection handling.
- Bridges HIR trait declarations and `TyTy::TypeBoundPredicate` reasoning.

## Risks
- Associated-type state is mutable and shared through placeholder objects, so reset/setup ordering is semantically important.
- The API exposes both mutable and const lookup paths plus error-node sentinels; callers must handle those conventions carefully.

## Test/build signals
- Signals include correct super-trait lookup, object-safety checking, associated-type projection behavior, and stable trait-item identity by `DefId`.
