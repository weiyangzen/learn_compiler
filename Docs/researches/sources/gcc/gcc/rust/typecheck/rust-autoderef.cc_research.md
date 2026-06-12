# Research: sources/gcc/gcc/rust/typecheck/rust-autoderef.cc

## Purpose
This file implements the actual autoderef/autoref search used to adapt receiver types for method calls, coercions, and overloaded dereference operations.

## Important APIs/data structures
- `Adjuster::adjust_type(...)` collapses an adjustment sequence to the final expected type.
- `Adjuster::try_deref_type(...)` resolves `Deref`/`DerefMut` lang-item methods and converts their return type into an `Adjustment`.
- `Adjuster::try_raw_deref_type(...)` converts `&T` to `T` as a plain indirection step.
- `Adjuster::try_unsize_type(...)` currently supports array-to-slice unsizing by creating an implicit `TyTy::SliceType`.
- `AutoderefCycle::cycle(...)` and `try_autoderefed(...)` implement the search loop.

## Control flow
- `resolve_operator_overload_fn(...)` probes methods named by a lang item, filters recursive/self-recursive candidates, selects a single method candidate, and applies substitution/inference for generic deref implementations.
- `try_autoderefed(...)` always tries the raw type first, then `&T`, then `&mut T` via subclass `select(...)`.
- `cycle(...)` repeatedly tests the current receiver, optionally tries unsize, rejects unsafe raw-pointer autoderef, then explores `Deref`, `DerefMut`, extra raw deref after trait deref, and plain reference indirection.
- The loop accumulates `Adjustment` entries so callers can later replay the exact receiver transformations.

## Dependencies
- Uses `MethodResolver`, `TraitResolver`, `SubstMapperInternal`, `TypeCheckContext`, `Analysis::Mappings`, and lang-item lookup utilities from `rust-type-util.h`.

## Integration points
- `MethodResolver` reuses this engine for method candidate discovery across borrowed and dereferenced receiver forms.
- `TypeCoercionRules` inherits `AutoderefCycle` to support reborrow and autoderef coercions.
- The returned deref operator function and required ref adjustment feed later method-call and codegen logic.

## Risks
- Recursive operator-overload avoidance is subtle and split across current-context checks and method filtering; regressions here could create infinite recursion or reject valid overloads.
- Unsizing currently only handles arrays to slices in this layer; broader DST behavior is delegated elsewhere.
- Several paths create implicit types and clones eagerly, so a mismatch between `ref`/`ty_ref` bookkeeping and later substitutions could be hard to diagnose.

## Test/build signals
- Debug traces (`rust_debug`) are dense and intentionally expose each autoderef attempt.
- Practical build signals are successful method lookup through chained `Deref` impls, correct slice unsizing, and absence of recursive deref ICEs.
