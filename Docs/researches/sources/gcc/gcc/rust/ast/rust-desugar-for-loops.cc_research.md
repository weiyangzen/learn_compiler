# Research: sources/gcc/gcc/rust/ast/rust-desugar-for-loops.cc

## Purpose
`rust-desugar-for-loops.cc` rewrites `for` loop AST nodes into a more primitive combination of `match`, `loop`, `let`, `break`, assignment, and lang-item-based iterator calls. The goal is to normalize high-level syntax before later analysis stages.

## Important APIs/Data Structures
The implementation centers on `DesugarForLoops::desugar(ForLoopExpr &)`, plus the nested `DesugarCtx` helper methods `make_break_arm()` and `make_continue_arm()`. `DesugarCtx` owns an `AST::Builder` and carries the source location used to construct replacement nodes.

The rewrite uses lang-item paths for `INTOITER_INTOITER`, `ITERATOR_NEXT`, `OPTION_SOME`, and `OPTION_NONE`. It builds `MatchCase`, `MatchExpr`, `LetStmt`, `LoopExpr`, `AssignmentExpr`, `BreakExpr`, and a final `BlockExpr` that yields the synthetic `#result` binding.

## Control Flow
`go(std::unique_ptr<Expr> &ptr)` asserts that the target expression is a loop of kind `For`, casts it to `ForLoopExpr`, calls `desugar`, and swaps the unique pointer with the new expression tree.

Inside `desugar`, control flow mirrors the documented Rust expansion. The iterator head is wrapped in `IntoIterator::into_iter`. The generated loop repeatedly calls `Iterator::next(&mut iter)`, matches on `Some(val)` versus `None`, assigns the next value into `#__next`, binds the user pattern from that temporary, executes the original loop body, and breaks on `None`. The whole structure is wrapped in a block containing `let #result = match ...` followed by `#result`.

## Dependencies
The file depends on `rust-desugar-for-loops.h`, `rust-ast-builder.h`, `rust-ast.h`, `rust-expr.h`, `rust-hir-map.h`, `rust-path.h`, `rust-pattern.h`, and `rust-stmt.h`. The key external contract is the builder API for constructing replacement AST nodes and the lang-item mapping for canonical iterator and option paths.

## Integration Points
This pass sits between parsing and later semantic phases that prefer explicit control-flow forms. It integrates closely with lang-item resolution because the desugared tree refers to iterator and option primitives by `LangItem::Kind`, not by hardcoded textual paths.

It also creates fresh bindings such as `#iter`, `#__next`, and `#result`, so name resolution and any binding-tracking analyses must understand the transformed AST rather than the original surface syntax.

## Risks
The transformation is intentionally impure and mutates the AST in place. That simplifies implementation but means any pass that held references into the original `ForLoopExpr` becomes invalid after rewrite.

The use of synthesized names with `#` prefixes assumes those identifiers are reserved or otherwise insulated from user code. If that assumption changes, capture or collision bugs are possible. Correctness also depends on lang items for iterator and option machinery being available.

## Test/Build Signals
Useful tests are `for` loops with complex patterns, side-effecting iterator heads, and bodies that depend on correct iteration order and scope. Since the pass generates lang-item-based calls, tests should also cover environments where iterator-related lang items are resolved correctly.

Entry-point `rust_assert` checks catch misuse when the pass is applied to the wrong expression kind, but there are no deeper structural assertions. Successful downstream parsing, name resolution, and type checking of desugared loops are the main correctness signals.
