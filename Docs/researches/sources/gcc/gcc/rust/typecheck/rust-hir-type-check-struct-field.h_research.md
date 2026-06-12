# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-struct-field.h

## Purpose
`rust-hir-type-check-struct-field.h` declares `TypeCheckStructExpr`, the helper used to type-check struct and enum-variant constructor expressions with explicit fields.

## Important APIs/Data Structures
- `TypeCheckStructExpr::Resolve(HIR::StructExprStructFields&)` is the public entry point.
- `make_missing_field_error(...)` centralizes diagnostics for omitted fields.
- Internal state tracks:
  - `struct_path_resolved` as the resolved `TyTy::ADTType*`,
  - `variant` as the active `TyTy::VariantDef*`,
  - `resolved_field_value_expr` as the current field value type,
  - `fields_assigned` and `adtFieldIndexToField` to detect duplicates and reorder fields.
- Field-specific visitors exist for identifier, identifier-with-value, and tuple-index forms.

## Control Flow
The header outlines a small stateful algorithm:
1. resolve the constructor path;
2. pick the concrete variant;
3. visit each supplied field and type-check its value;
4. detect duplicates/missing fields;
5. optionally synthesize missing fields from a struct base;
6. reorder fields into ADT order for later backend assumptions.

## Dependencies
- Shared checker base utilities.
- Full HIR definitions from `rust-hir-full.h`.
- Type resolution through `rust-hir-type-check-type.h`.
- TyTy ADT and field types from `rust-tyty.h`.

## Integration Points
Expression type checking delegates struct-constructor handling to this helper instead of implementing field logic inline. The comment in `rust-hir-type-check-expr.h` confirms that struct-field node visitors are intentionally routed here.

## Risks
- The helper owns significant mutable per-expression state, so reuse across expressions would be unsafe; the static `Resolve` API avoids that by constructing a fresh checker each time.
- Correctness depends on field ordering because later GIMPLE lowering expects constructor fields to already match ADT layout order.
- Union constructors have stricter rules than structs, and the state layout hints that special handling is easy to get wrong if extended later.

## Test/Build Signals
The dedicated header and helper-specific diagnostic constructor suggest struct-expression tests are expected to check not just type compatibility but also duplicate-field and missing-field diagnostics. The field-ordering map is also a backend-facing signal that constructor typing is coupled to successful lowering, not only to frontend validation.
