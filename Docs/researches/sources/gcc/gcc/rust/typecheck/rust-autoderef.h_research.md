# Research: sources/gcc/gcc/rust/typecheck/rust-autoderef.h

## Purpose
This header defines the reusable autoderef adjustment model used by method lookup, coercion, and operator overloading. It provides the vocabulary for recording how a receiver type was transformed during lookup.

## Important APIs/data structures
- `Adjustment` models one conversion step: `IMM_REF`, `MUT_REF`, `DEREF`, `DEREF_MUT`, `INDIRECTION`, `UNSIZE`, or `ERROR`.
- `Adjustment` also stores operator-overload metadata for deref steps, including the chosen `TyTy::FnType*` and any required reference adjustment.
- `Adjuster` exposes `adjust_type(...)`, `try_deref_type(...)`, `try_raw_deref_type(...)`, and `try_unsize_type(...)`.
- `AutoderefCycle` is the abstract search engine. Subclasses implement `select(TyTy::BaseType&)` and optionally `try_hook(...)`.

## Control flow
- `AutoderefCycle` owns the mutable `adjustments` vector and an `autoderef_flag` that can disable deeper deref search.
- Callers subclass `AutoderefCycle`, provide a selection predicate, then invoke `cycle(...)` to try raw receiver, borrowed forms, unsize, trait-based deref, and raw indirection in sequence.

## Dependencies
- Depends on `rust-tyty.h` for the `TyTy::*` type hierarchy and lang-item-aware deref handling.

## Integration points
- Used directly by `TypeCoercionRules` and `MethodResolver`.
- `Adjustment` sequences are later stored in `TypeCheckContext` so code generation can replay deref/reborrow behavior.

## Risks
- The API relies heavily on raw pointers and clone-based type handling, so ownership and lifetime discipline live outside this header.
- The distinction between `DEREF`/`DEREF_MUT` and plain `INDIRECTION` is semantically important; misuse would confuse codegen and trait resolution.

## Test/build signals
- There are no direct tests here; the signal is downstream correctness of method dispatch, coercions, and overloaded dereference.
- Debugging support is mainly `Adjustment::as_string()` and `type_string(...)`.
