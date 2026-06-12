# Research: sources/gcc/gcc/rust/ast/rust-desugar-question-mark.h

## Purpose
`rust-desugar-question-mark.h` declares the AST rewrite pass for the Rust `?` operator.

## Important APIs/Data Structures
The public API is `DesugarQuestionMark::go(std::unique_ptr<Expr> &ptr)`, which rewrites one expression node in place. Internally, the class declares a private constructor and `desugar(ErrorPropagationExpr &)` helper.

## Control Flow
The comments document the intended expansion from `<expr>?` into a `match` over `Try::into_result(<expr>)` with `Ok` and `Err` arms. The API shape makes the pass expression-local: callers identify an `ErrorPropagationExpr`, then hand ownership of the expression pointer to the pass for replacement.

## Dependencies
The header includes `rust-expr.h`, which is sufficient for the public signature because the implementation constructs the replacement tree elsewhere.

## Integration Points
This pass plugs into any AST normalization stage that walks expressions after parsing. It depends on downstream semantic support for the `Try` protocol and on callers applying it only to the correct expression kind.

## Risks
The header represents a deliberately narrow interface, so all policy and edge-case handling are hidden in the implementation. The comments already hint at one complexity area: interaction with try blocks, which is not trivial even though the public API looks simple.

## Test/Build Signals
Build validation is mainly signature compatibility with `Expr` and `ErrorPropagationExpr`. Runtime tests should verify that the in-place rewrite preserves ordinary `?` behavior and rejects or mishandles unsupported contexts in predictable ways.
