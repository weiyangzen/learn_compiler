# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-block.h

## Purpose
This header declares the lowering helpers for block-structured expressions: regular blocks, unsafe blocks, `if`/`if let`, loops, and match-like expression-with-block forms.

## Important APIs/Data Structures
`ASTLoweringBlock` lowers `AST::BlockExpr` and `AST::UnsafeBlockExpr`, tracking whether the lowered block terminates control flow. `ASTLoweringIfBlock` handles `IfExpr` and `IfExprConseqElse`. `ASTLoweringIfLetBlock` lowers `if let` constructs and exposes a private `desugar_iflet` helper that produces match-based HIR. `ASTLoweringExprWithBlock` is the dispatcher that accepts any `AST::ExprWithBlock` subtype and forwards to the dedicated lowering path.

## Control Flow
Each class follows the same static-entry pattern: instantiate a visitor, visit the AST node, register the resulting HIR expression if non-null, set termination information, and return the lowered node. Loop and unsafe-block lowering construct additional HIR wrappers around a lowered block body and optional loop labels.

## Dependencies
The header depends on diagnostics and the shared lowering base. It also relies on HIR block, loop, match, and if-expression types declared elsewhere.

## Integration Points
`ASTLoweringExpr` delegates all block-form expressions here, which keeps expression lowering focused on non-block expressions. Function bodies and trait/impl method bodies also route through `ASTLoweringBlock`.

## Risks
The header makes termination tracking part of the API contract, so callers must pass and honor the `bool *terminated` out-parameter. `if let` lowering is semantically nontrivial because it desugars into match-based HIR rather than preserving the original AST shape.

## Test/Build Signals
Tests for block tail-expression normalization, unsafe blocks, loop labels, `if let` semantics, and expression-termination propagation are the main signals for this code path.
