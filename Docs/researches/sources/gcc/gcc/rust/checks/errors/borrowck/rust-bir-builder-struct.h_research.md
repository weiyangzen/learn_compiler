# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-builder-struct.h

## Purpose
- Provides a focused builder for struct literal field initialization, separating aggregate-field collection from the much larger general expression builder.
- Ensures struct field values are lowered, coerced to field types, and emitted in the variant's field order expected by BIR aggregate initialization.

## Important APIs/Data Structures
- `StructBuilder` inherits from `AbstractBuilder` and `HIR::HIRFullVisitor`.
- Holds `TyTy::VariantDef *struct_ty` as contextual type information and `std::vector<PlaceId> init_values` as the output accumulator.
- `build(HIR::StructExprStructFields&)` visits all provided fields and returns the collected initializer places.
- `handle_named_field` resolves named fields to indices and applies `coercion_site` before storing the value.

## Control Flow
- `build()` iterates over struct fields and dispatches each to a dedicated visitor override.
- Identifier shorthand fields resolve an existing variable directly; value-bearing fields lower their subexpression through `ExprStmtBuilder`.
- Tuple-style fields use explicit indices, while named fields perform lookup against `struct_ty`.
- Nearly every non-struct-related `visit(...)` override is `rust_unreachable`, reinforcing that this visitor should only process struct field nodes.

## Dependencies
- Includes `rust-bir-builder-internal.h`, `rust-bir-builder-expr-stmt.h`, and `rust-hir-expr.h`.
- Depends on `TyTy::VariantDef`, field lookup APIs, and common coercion helpers.

## Integration Points
- Invoked from `ExprStmtBuilder::visit(HIR::StructExprStructFields&)`.
- Supplies the `InitializerExpr` payload for struct aggregate construction in BIR.

## Risks
- `init_values` are appended in visitation order; correctness depends on HIR field traversal matching the intended aggregate order after lookup/coercion.
- The visitor is intentionally narrow, so accidentally dispatching unrelated HIR nodes into it will hard-fail.
- Struct update syntax or more complex aggregate forms are not handled in this header.

## Test/Build Signals
- Heavy use of `rust_unreachable` makes debug runs effective for catching misuse.
- Successful compilation with HIR field node types and `VariantDef` APIs is the primary build signal.
