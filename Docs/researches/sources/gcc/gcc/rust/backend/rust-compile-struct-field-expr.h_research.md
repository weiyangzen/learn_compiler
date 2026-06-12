# Research: sources/gcc/gcc/rust/backend/rust-compile-struct-field-expr.h

## Purpose
Declares the helper that lowers a single HIR struct-expression field into a backend `tree`.

## Important APIs/Data Structures
- `CompileStructExprField::Compile(HIR::StructExprField &field, Context *ctx)` is the sole public API.
- Protected `visit(...)` overloads cover identifier shorthand, identifier-with-value, and index-with-value field forms.
- The class stores one `tree translated` result.

## Control Flow
- The design is visitor-like but not based on the full HIR visitor hierarchy; the `.cc` implementation manually dispatches on field kind.
- This keeps the surface area small and focused on just the three field representations.

## Dependencies
- Depends on `rust-compile-base.h` for `HIRCompileBase`, `Context`, and `tree`.
- Requires HIR struct-field declarations from transitive includes.

## Integration Points
- Used by struct literal lowering code to compute each field initializer before aggregate construction.
- Its shorthand-field visitor is conceptually coupled to ordinary expression/path compilation.

## Risks
- The header exposes no default/fallback behavior, so callers rely on the implementation to keep `translated` out of `error_mark_node`.
- New struct-field variants in HIR require coordinated updates to both this header and the manual dispatcher.

## Test/Build Signals
- Primary compile-time risk is API drift in `HIR::StructExprField` subclasses.
- Functional behavior is concentrated in the `.cc`; this header mainly constrains shape and ownership.
