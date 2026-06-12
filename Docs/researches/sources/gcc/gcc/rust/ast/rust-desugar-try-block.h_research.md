# Research: sources/gcc/gcc/rust/ast/rust-desugar-try-block.h

## Purpose
`rust-desugar-try-block.h` declares the AST rewrite pass for `try` block expressions.

## Important APIs/Data Structures
The public interface is `DesugarTryBlock::go(std::unique_ptr<Expr> &ptr)`. Internally, the class keeps a private constructor and a `desugar(TryExpr &)` helper.

## Control Flow
The interface indicates a local in-place expression rewrite, not a whole-crate visitor. Callers identify a `TryExpr`, then pass ownership of its `Expr` pointer so the pass can replace it with a normalized form.

## Dependencies
The header includes `rust-expr.h`, exposing only the expression-level dependency needed for the public API.

## Integration Points
This pass belongs in AST normalization alongside the `?` desugar. It expects callers to schedule it when try-block syntax should be converted into explicit `Try` protocol operations before later lowering or type checking.

## Risks
The header comment says “FIXME: Add documentation,” which is itself a maintenance risk: the public declaration does not explain supported versus unsupported try-block forms. Consumers need the implementation or external pipeline knowledge to understand the actual feature boundary.

## Test/Build Signals
Build signals are limited to signature and linkage correctness. Runtime validation should confirm that the pass rewrites `TryExpr` nodes only and that unsupported forms are surfaced consistently by the implementation.
