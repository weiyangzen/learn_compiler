# Research: sources/gcc/gcc/rust/typecheck/rust-coercion.h

## Purpose
This header declares the Rust implicit coercion engine. It covers never-type coercions, reference/raw-pointer coercions, limited unsizing, and general unification-backed coercion attempts.

## Important APIs/data structures
- `TypeCoercionRules::CoercionResult` carries both the resulting type and the `Adjustment` sequence needed to reach it.
- Static entry points `Coerce(...)` and `TryCoerce(...)` distinguish committed coercions from speculative probes.
- `coerce_never(...)`, `coerce_unsafe_ptr(...)`, `coerce_borrowed_pointer(...)`, and `coerce_unsized(...)` implement major coercion categories.
- `coerceable_mutability(...)` and the diagnostic helpers expose shared mutability/object-safety policy.
- The class inherits `AutoderefCycle`, using autoderef search during certain reference coercions.

## Control flow
- Callers typically start with `TryCoerce(...)` during candidate filtering and use `Coerce(...)` when they need inference side effects to commit.
- Subclass hook `select(...)` is used by the autoderef cycle to test whether a dereferenced receiver now unifies with the expected type.

## Dependencies
- Depends on `rust-autoderef.h`, `rust-hir-type-check.h`, and `expected.h`.
- Uses `Analysis::Mappings` and `TypeCheckContext` through the implementation.

## Integration points
- Used by expression checking, method candidate selection, and cast resolution.
- Supplies adjustment sequences that downstream code generation and method invocation logic must preserve.

## Risks
- The API mixes semantic success/failure, diagnostic policy, and inference commit behavior in a single object.
- Unsizing is represented as `tl::expected`, so callers must distinguish ordinary mismatch from unsafe mismatch.

## Test/build signals
- Call-site behavior usually reveals correctness: accepted assignments/returns/matches, correct mutability diagnostics, and proper autoderef-backed reborrows.
