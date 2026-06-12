# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-builder-expr-stmt.h

## Purpose
- Declares the main visitor that lowers HIR expressions and statements into BIR places and CFG fragments.
- Defines the supported lowering surface for most executable Rust syntax inside borrow-checked functions.

## Important APIs/Data Structures
- `ExprStmtBuilder` inherits from `AbstractExprBuilder` and `HIR::HIRStmtVisitor`.
- `build(HIR::Expr&, PlaceId)` is the public entry point, returning the `PlaceId` that represents the expression result.
- `visit_list` provides bulk lowering for vectors of HIR child nodes.
- `setup_loop`, `get_label_ctx`, and `get_unnamed_loop_ctx` support loop/label control-flow lowering.
- The header enumerates a broad matrix of `visit(...)` overrides for expression, block, and statement node kinds, plus no-op handlers for non-executable HIR items.

## Control Flow
- Runtime lowering flow is visitor-driven: `build()` delegates to `visit_expr`, which is inherited from `AbstractExprBuilder`.
- The header defines which syntax categories are expected to produce executable BIR and which are ignored or delegated elsewhere.
- Statements and expressions share one visitor class, which keeps scope and CFG mutation centralized in a single builder.

## Dependencies
- Includes `rust-hir-expr.h`, `rust-hir-visitor.h`, and `rust-bir-builder-internal.h`.
- Depends on `BuilderContext`, `PlaceId`, `BasicBlockId`, and the common builder helpers declared in the internal header.

## Integration Points
- Instantiated by `Builder` for function-body lowering.
- Reused by `LazyBooleanExprBuilder` and `StructBuilder` for fallback lowering of nested subexpressions.
- Its override list effectively defines the syntax supported by the BIR lowering stage that later feeds fact collection and Polonius.

## Risks
- The header advertises support for many constructs, but actual behavior depends on the `.cc` file; mismatches between declaration and implementation would be hard to spot without integration tests.
- Empty or delegated handlers for non-executable items are necessary, but they also make it easy to accidentally ignore a node kind if the HIR evolves.

## Test/Build Signals
- A compile break here is an immediate signal that the HIR visitor interface changed.
- The explicit visitor matrix is a useful maintenance checklist for new expression kinds added to the front end.
