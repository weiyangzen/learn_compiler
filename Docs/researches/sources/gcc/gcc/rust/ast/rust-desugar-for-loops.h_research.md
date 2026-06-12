# Research: sources/gcc/gcc/rust/ast/rust-desugar-for-loops.h

## Purpose
`rust-desugar-for-loops.h` declares the AST-level normalization pass that lowers `for` loops into more primitive Rust constructs.

## Important APIs/Data Structures
The public API is `DesugarForLoops::go(std::unique_ptr<Expr> &ptr)`, which rewrites an expression in place. Internally, the class declares a private constructor, a nested `DesugarCtx`, and a `desugar(ForLoopExpr &)` helper.

`DesugarCtx` packages an `AST::Builder`, a source location, helper methods for match-arm construction, and the synthesized identifier spellings `#val`, `#__next`, `#iter`, and `#result`.

## Control Flow
The declaration and comments document the exact target expansion: `for <pat> in <head> <body>` becomes a block containing iterator construction, a `loop`, and a `match` over `Iterator::next`. The pass owns the full rewrite rather than delegating pieces to later lowering.

The interface is deliberately expression-local. Callers provide one `Expr` pointer, and the pass either asserts the pointer is a `ForLoopExpr` or replaces it with the desugared form.

## Dependencies
The header includes `rust-ast-builder.h` and `rust-expr.h`, which reflects the implementation strategy: construct a new expression tree programmatically instead of mutating fields of the old node.

## Integration Points
This pass plugs into AST normalization and depends on the builder API plus later semantic handling of newly created bindings. The comment explicitly notes that an HIR-level desugar would be cleaner but would require wider type-checking and name-resolution changes.

## Risks
The comments expose an architectural tradeoff: performing the rewrite in AST creates extra bindings before the frontend’s later stages are fully isolated from name-resolution state. That means the pass is semantically convenient for the current architecture but increases coupling.

The hardcoded synthetic identifier names and exact rewrite shape are part of the compiler contract once downstream passes start depending on them.

## Test/Build Signals
Build signals are straightforward linkage against `Builder`, `Expr`, and `ForLoopExpr`. Runtime confidence comes from tests that confirm the generated primitive form preserves Rust `for` semantics, especially binding scope, iteration order, and break behavior.
