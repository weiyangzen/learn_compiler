# Research: sources/gcc/gcc/rust/typecheck/rust-casts.h

## Purpose
This header defines the cast-checking entry point used for Rust `as` expressions. It wraps explicit cast semantics around the broader coercion engine.

## Important APIs/data structures
- `TypeCastRules::resolve(...)` is the public entry point and returns `TypeCoercionRules::CoercionResult`.
- `check(...)`, `cast_rules(...)`, and `check_ptr_ptr_cast()` split the work into high-level validation, simple cast tables, and pointer/reference-specific logic.
- `emit_cast_error(...)` centralizes diagnostics.
- The class stores source/target types as `TyTy::TyWithLocation` so diagnostics can reference both endpoints.

## Control flow
- Callers invoke the static `resolve(...)`, which constructs a `TypeCastRules` instance and runs `check(...)`.
- The implementation first tries explicit cast rules, then falls back to coercion probing when Rust allows a cast after a legal coercion.

## Dependencies
- Depends on `rust-tyty.h` for the type system and `rust-coercion.h` for coercion fallback and mutability helpers.

## Integration points
- Used from expression type checking for `HIR::TypeCastExpr`.
- Shares result and diagnostic conventions with the general coercion layer.

## Risks
- The header exposes a coercion-shaped result for casts, so callers must remember that not every successful result came from a direct cast rule.
- Cast correctness depends on matching Rust's special cases for pointers, references, integers, and inference variables.

## Test/build signals
- Main signals are correct acceptance/rejection of `as` expressions and emission of the right Rust error code families.
