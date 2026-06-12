# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-struct.cc

## Purpose
`rust-hir-type-check-struct.cc` implements struct/union/enum-variant constructor expression checking for field-based constructors. It verifies the constructor path names an ADT, checks each supplied field against the selected variant field type, supports struct update syntax, and normalizes field order for backend consumption.

## Important APIs/Data Structures
- `TypeCheckStructExpr::Resolve` is the public entry point.
- `resolve(...)` drives the full constructor validation.
- Field visitors:
  - `visit(HIR::StructExprFieldIdentifierValue&)`
  - `visit(HIR::StructExprFieldIndexValue&)`
  - `visit(HIR::StructExprFieldIdentifier&)`
- Internal tracking uses `fields_assigned` and `adtFieldIndexToField` to detect duplicates and rebuild ordered ownership.
- Diagnostics include `E0574`, `E0560`, `E0062`, and `E0063`.

## Control Flow
The algorithm is:
1. resolve the constructor path with `TypeCheckExpr`;
2. require an ADT result;
3. if there is a struct base, resolve it and unify it with the constructor type;
4. choose the active variant, using context variant-definition mappings for enums;
5. visit each explicit field, looking up the destination field, resolving the value expression or shorthand identifier, coercing it to the field type, and recording the assignment;
6. if any fields are missing:
   - for unions, require exactly one explicit field and no base;
   - without a base, emit a missing-field error;
   - with a base, synthesize implicit field-access expressions for missing fields and insert them into the constructor;
7. for unions, compute `union_index`;
8. for non-unions, reorder the constructor fields into declared ADT field order and transfer ownership back to the HIR node;
9. return the resolved ADT type.

## Dependencies
- Expression typing from `rust-hir-type-check-expr.h`.
- Shared checker utilities and coercion logic from `rust-hir-type-check.h` and `rust-type-util.h`.
- Diagnostics via `rust-diagnostics.h`.

## Integration Points
`TypeCheckExpr` delegates struct-expression field checking here. The transformed HIR field ordering and synthesized base-field accesses are not just type-check side effects; they directly prepare the HIR for later compilation stages.

## Risks
- The file mutates the HIR by appending synthesized fields and replacing the field vector with ordered ownership. That is powerful but makes type checking semantically stateful.
- Base-struct update support clones expressions and manufactures synthetic mappings; any mismatch there could affect diagnostics, borrow checking, or code generation later.
- Union handling is fragile because it mixes semantic validation with backend bookkeeping (`union_index`).
- Shorthand field resolution builds a temporary path expression to reuse existing logic, which is pragmatic but couples field shorthand semantics to ordinary path lookup behavior.

## Test/Build Signals
The code contains backend-oriented comments explaining why field order must match type declaration order for GIMPLE lowering. The detailed error codes and custom missing-field message builder indicate this path is expected to be covered by both semantic and lowering-sensitive tests.
