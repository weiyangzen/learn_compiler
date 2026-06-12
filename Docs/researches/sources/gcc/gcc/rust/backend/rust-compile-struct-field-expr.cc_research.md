# Research: sources/gcc/gcc/rust/backend/rust-compile-struct-field-expr.cc

## Purpose
Lowers individual HIR struct-expression fields into backend value trees, handling both explicit `field: value` forms and shorthand field initialization.

## Important APIs/Data Structures
- `CompileStructExprField::Compile(HIR::StructExprField &field, Context *ctx)` dispatches manually on `StructExprFieldKind`.
- `visit(HIR::StructExprFieldIdentifierValue&)` and `visit(HIR::StructExprFieldIndexValue&)` both compile the stored value expression directly.
- `visit(HIR::StructExprFieldIdentifier&)` synthesizes a temporary `HIR::PathInExpression` from the field name and reuses normal expression compilation.

## Control Flow
- The static entry point constructs a visitor-like helper and switches on `field.get_kind()`.
- Explicit value-bearing field kinds are trivial one-step delegation to `CompileExpr::Compile`.
- Shorthand field syntax is normalized by cloning node mappings, constructing a path segment/path expression object, and handing that synthetic expression to the standard expression compiler.

## Dependencies
- Depends on `rust-compile-expr.h` for the actual expression lowering.
- Depends on HIR struct-field and path-expression types to build the shorthand desugaring.
- Uses `error_mark_node` as the default result sentinel.

## Integration Points
- Intended for struct literal or enum-variant initializer lowering, where each field must become a value tree before aggregate construction.
- The shorthand path trick keeps name resolution centralized in the regular expression/path compiler rather than duplicating binding lookup here.

## Risks
- Synthetic path construction copies the field mappings twice; if downstream passes assume stronger identity properties than copied mappings provide, shorthand fields can resolve incorrectly.
- The manual `switch` must stay synchronized with `StructExprFieldKind`; otherwise new field kinds will be silently unhandled.

## Test/Build Signals
- Good tests are shorthand field initialization, explicit named fields, tuple-index fields, and error cases where the shorthand identifier is unresolved.
- Breakage typically shows up as wrong field values in aggregate constructors rather than type-level failures.
