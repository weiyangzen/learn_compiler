# Research: sources/gcc/gcc/rust/ast/rust-desugar-try-block.cc

## Purpose
`rust-desugar-try-block.cc` implements AST desugaring for `try { ... }` expressions. In its current form, it supports only the minimal case of a try block whose value is its tail expression and rewrites that value through `Try::from_ok`.

## Important APIs/Data Structures
The pass exposes `DesugarTryBlock::go(std::unique_ptr<Expr> &ptr)` and implements `DesugarTryBlock::desugar(TryExpr &)`. It uses `AST::Builder`, `TryExpr`, `BlockExpr`, and a lang-item path for `TRY_FROM_OK`.

## Control Flow
`go()` asserts the expression kind is `Try`, casts the node, invokes `desugar`, and replaces the original pointer.

`desugar()` extracts the underlying `BlockExpr`. If the block has any statements, it emits `rust_sorry_at` and refuses full desugaring support for that case. Otherwise it chooses the block tail expression if present, or an empty tuple expression if not, wraps that value in a `Try::from_ok(...)` call, and returns a new block containing the call.

The control flow here is intentionally narrow and incomplete; it handles value packaging, not general try-block statement sequencing.

## Dependencies
The file depends on `rust-desugar-try-block.h`, `rust-ast-builder.h`, and `rust-expr.h`. It also relies on lang-item path construction for the `Try` trait’s success-construction hook.

## Integration Points
This pass is part of the same AST normalization family as the `?` desugar. It prepares `try` expressions for later semantic analysis by rewriting successful completion into an explicit `Try::from_ok` call. Its intended eventual interaction with `?` is important because question-mark desugaring inside try blocks needs different control-flow behavior.

## Risks
The implementation is explicitly incomplete. Any try block containing statements triggers a `rust_sorry_at` diagnostic, so support is partial by design. That means callers and tests must not assume general Rust try-block semantics are available.

Because the desugar wraps only the tail value, future expansion to support statements and internal `?` propagation will likely require a different control-flow shape, not just small edits to this implementation.

## Test/Build Signals
Relevant tests are empty `try {}` blocks and single-tail-expression try blocks that lower into `Try::from_ok`. Negative tests should confirm that try blocks with statements produce the expected “cannot desugar” diagnostic.

The strongest structural signal is the explicit `rust_assert` at entry and `rust_sorry_at` for unsupported forms. Semantic confidence requires integration with whatever frontend stages consume `Try::from_ok` calls.
