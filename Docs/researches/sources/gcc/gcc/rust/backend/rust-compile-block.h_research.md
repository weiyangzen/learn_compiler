# Research: sources/gcc/gcc/rust/backend/rust-compile-block.h

## Purpose
This header declares the block-oriented lowering helpers used for HIR expressions that introduce nested control-flow scopes: plain blocks, `if`/`else`, and other expression-with-block forms.

## Important APIs/Data Structures
- `CompileBlock::compile(HIR::BlockExpr&, Context*, Bvariable*)` lowers a block and optionally stores its resulting value into a temporary/result variable.
- `CompileConditionalBlocks` lowers `HIR::IfExpr` and `HIR::IfExprConseqElse`.
- `CompileExprWithBlock` is a small dispatcher for block-valued expressions used specifically in nested `else` handling.
- All three classes inherit from `HIRCompileBase`, and the latter two also implement `HIR::HIRExpressionVisitor`.

## Control Flow
- Public static `compile` methods construct a short-lived visitor and dispatch on the HIR node.
- Result propagation is explicit: callers supply a `Bvariable*` when they need block expressions to assign into an outer temporary.
- Unsupported expression kinds in the visitors are intentionally no-ops because these helpers are only meant for block-bearing expression subsets.

## Dependencies
- Includes `rust-compile-base.h`, `rust-hir-expr.h`, and `rust-hir-visitor.h`.
- Uses `Context`, `Bvariable`, and HIR block/if expression node types.

## Integration Points
- `rust-compile-expr.cc` uses these helpers for block expressions and conditional expressions.
- The helpers rely on `CompileStmt`/`CompileExpr` in the implementation to lower statements and final expressions within a block.

## Risks
- The visitor classes deliberately ignore most HIR expression forms; misuse outside the intended subset would silently produce no result.
- Block result passing via optional temporaries is simple but easy to misuse if caller and callee disagree about value-vs-statement contexts.

## Test/Build Signals
- There are no assertions or diagnostics in the declarations, so failures show up in the implementation or downstream GCC tree validation.
- Because these classes are narrowly scoped, integration tests around `if` expressions, block expressions, and nested `else` branches are the main confidence signal.
