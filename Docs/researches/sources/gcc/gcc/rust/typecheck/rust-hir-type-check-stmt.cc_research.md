# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-stmt.cc

## Purpose
`rust-hir-type-check-stmt.cc` implements statement-level type checking. It is a dispatcher that routes each statement or item-like statement node to the correct expression, pattern, item, extern-item, or type resolver and returns the resulting TyTy type.

## Important APIs/Data Structures
- `TypeCheckStmt::Resolve(HIR::Stmt&)` is the only public entry point.
- `visit(HIR::ExprStmt&)` delegates to `TypeCheckExpr`.
- `visit(HIR::LetStmt&)` coordinates initializer typing, optional declared type typing, coercion, and pattern typing.
- Item-like statement visitors delegate to `TypeCheckItem` or `TypeCheckTopLevelExternItem`.
- The result is stored in the per-visitor `infered` pointer.

## Control Flow
The control flow is intentionally thin:
- expression statements resolve to the expression type;
- empty statements produce unit;
- extern blocks eagerly resolve each extern item;
- constant statements resolve declared type and initializer, then coerce the initializer into the declared type and cache the result;
- let statements always return unit, but internally resolve the initializer expression if present, resolve an explicit declared type if present, and then pick one of four paths:
  - declared type plus initializer: coerce initializer to declared type, then type the pattern against the declared type;
  - declared type only: type the pattern against the declared type;
  - initializer only: type the pattern against the initializer type;
  - neither: synthesize a general `TyTy::InferType` and type the pattern against it.
- path/type and item-like statements simply delegate to the specialized resolver for that node kind.

## Dependencies
- Type, expression, impl-item, item, and pattern resolvers from adjacent files.
- Coercion helpers from `rust-type-util.h`.
- Unit/infer types from `rust-tyty.h` via included headers.

## Integration Points
This file is the statement-level glue used inside block expressions and function bodies. It ensures bindings introduced by statements are typed and inserted into context before subsequent expressions are checked.

## Risks
- `visit(HIR::ExternBlock&)` resolves children but does not set `infered`, so callers must understand extern blocks are side-effecting rather than value-producing statements.
- The code allows `let x;` by synthesizing an inference type, which is useful for progressive checking but can defer hard errors to later inference-variable computation.
- Statement typing inherits any bugs from delegated visitors, so it can mask root causes if only the top-level statement result is inspected.

## Test/Build Signals
The file contains a comment noting that some visited nodes “should not be part of this visitor,” which signals an implementation compromise rather than a final design. Its primary test signal is behavioral: correct let-binding coercion and delegated item resolution are prerequisites for almost every function-body test.
