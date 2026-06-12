# Research: sources/gcc/gcc/rust/typecheck/rust-casts.cc

## Purpose
This file implements Rust explicit cast validation. It encodes the front end's current table of legal `as` conversions and defers to coercion when Rust allows a cast after an implicit conversion.

## Important APIs/data structures
- `TypeCastRules::check(...)` orchestrates direct cast rules, coercion probing, and final error emission.
- `cast_rules()` handles primitive/inference/reference/pointer categories via `TyTy::TypeKind`.
- `check_ptr_ptr_cast()` performs deeper pointer/reference checks, including mutability and recursive inner-type casting.
- `emit_cast_error(...)` chooses Rust-specific error codes like `E0054`, `E0604`, `E0620`, and `E0606`.

## Control flow
- `resolve(...)` constructs a rule object and calls `check(...)`.
- `check(...)` first runs `cast_rules()`. If that fails, it tries `TypeCoercionRules::TryCoerce(...)`; on success it reruns full `Coerce(...)` so inference side effects commit.
- `cast_rules()` destructures the source type, switches on its kind, and validates target kinds for inference, integer, float, bool, reference, function-pointer, and raw-pointer cases.
- Pointer-to-pointer and reference-to-reference cases route through `check_ptr_ptr_cast()`, which recursively validates underlying types and mutability compatibility.

## Dependencies
- Uses `rust-coercion.h` and `rust-tyty-util.h`.
- Relies on `TypeCoercionRules::coerceable_mutability(...)` and `TyTy::TyWithLocation`.

## Integration points
- Called by `TypeCheckExpr::visit(HIR::TypeCastExpr&)`.
- Depends on the coercion engine to keep cast behavior aligned with legal implicit conversions and inference commitments.

## Risks
- The cast matrix is partial by nature; unsupported Rust corner cases will appear as front-end rejections rather than delayed backend failures.
- Reference and dyn-object behavior is intentionally delegated to coercion in some cases, so cast/coercion boundaries are easy to break when either side changes.
- Pointer casts at cast sites are intentionally more permissive than plain coercions; future refactors must preserve that asymmetry.

## Test/build signals
- Strong signals are explicit error codes and message wording, plus successful compilation of numeric, pointer, and reference cast cases.
- The comments link directly to rustc's cast logic, indicating this file is expected to track Rust behavior closely.
