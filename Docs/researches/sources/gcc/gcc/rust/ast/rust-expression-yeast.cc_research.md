# Research: sources/gcc/gcc/rust/ast/rust-expression-yeast.cc

## Purpose

This implementation file wires `ExpressionYeast` into the Rust AST and defines the concrete desugar dispatch for a small set of expression forms. It is an orchestration layer: it does not implement the desugars itself, but decides when to invoke them and ensures traversal continues after any in-place rewrite.

## Important APIs/Data Structures

- `ExpressionYeast::go(AST::Crate &crate)`
  Starts traversal by delegating to `PointerVisitor::visit(crate)`.
- `ExpressionYeast::dispatch_loops(std::unique_ptr<Expr> &loop_expr)`
  Casts the expression to `BaseLoopExpr` and switches on `BaseLoopExpr::Kind`.
- `ExpressionYeast::reseat(std::unique_ptr<Expr> &expr)`
  Main rewrite hook. It branches on `expr->get_expr_kind()` and triggers the relevant desugar pass.

Important external rewrite APIs used here:

- `DesugarQuestionMark::go(expr)`
- `DesugarTryBlock::go(expr)`
- `DesugarForLoops::go(loop_expr)`
- `DesugarWhileLet::go(loop_expr)`

The file relies on `Expr::Kind` and `BaseLoopExpr::Kind` tags from the AST to avoid RTTI-based multi-branch dispatch beyond the one `static_cast` used after confirming a loop kind at the expression layer.

## Control Flow

The runtime flow is straightforward and important:

1. `go(crate)` calls the inherited pointer visitor over the crate root.
2. For each expression ownership slot encountered, `reseat(expr)` is called.
3. `reseat` switches on `expr->get_expr_kind()`.
4. For `ErrorPropagation`, it invokes `DesugarQuestionMark::go(expr)`.
5. For `Try`, it invokes `DesugarTryBlock::go(expr)`.
6. For `Loop`, it invokes `dispatch_loops(expr)`.
7. `dispatch_loops` casts to `BaseLoopExpr`, inspects `get_loop_kind()`, and dispatches:
   - `For` -> `DesugarForLoops::go(loop_expr)`
   - `WhileLet` -> `DesugarWhileLet::go(loop_expr)`
   - Other loop kinds -> no rewrite
8. After any optional rewrite, `reseat` always calls `visit(expr)` so traversal continues into the current or replaced subtree.

That last step is the key design choice in the file: desugaring happens pre-order at the pointer slot, then traversal descends into the post-rewrite node graph.

## Dependencies

- `rust-expression-yeast.h`
  Declares the pass.
- `rust-ast-visitor.h`
  Pulls in visitor machinery needed by the pointer traversal implementation.
- `rust-desugar-question-mark.h`
- `rust-desugar-try-block.h`
- `rust-desugar-for-loops.h`
- `rust-desugar-while-let.h`
- `rust-expr.h`
  Supplies `Expr`, `BaseLoopExpr`, and expression/loop kind enums.

This file is fully dependent on the AST tag taxonomy staying in sync with the desugar helper inventory.

## Integration Points

- Integrated into crate-wide AST processing through `ExpressionYeast::go`.
- Consumes AST node kind tags from `rust-expr.h`.
- Delegates real rewrites to dedicated desugar modules, making this file the central router for expression desugaring passes.
- Produces an AST shape that later analysis, name resolution, and lowering phases can consume without handling these sugar forms directly.

## Risks

- `dispatch_loops` uses `static_cast<BaseLoopExpr &>` after only checking `Expr::Kind::Loop`. That assumes every `Loop`-kind expression is backed by a `BaseLoopExpr` subclass.
- New desugarable expression kinds must be added manually to the `reseat` switch; otherwise they silently remain in sugared form.
- Traversal occurs after rewriting. If a desugar helper accidentally reintroduces the same sugar node shape, this pass could revisit transformed structures in unexpected ways.
- Only `For` and `WhileLet` loops are rewritten here; plain `while` and infinite `loop` are intentionally left untouched, which is correct only if later phases are designed to consume them directly.

## Test/Build Signals

- The file has no diagnostics or assertions, so test confidence has to come from AST transformation tests that verify both rewrite selection and continued traversal into rewritten children.
- The compact switch-based routing makes regression tests straightforward: one test per `Expr::Kind`/`BaseLoopExpr::Kind` branch is enough to cover the local logic.
- Build sensitivity is high around enum drift: adding or renaming `Expr::Kind` or `BaseLoopExpr::Kind` members without updating this file can leave behavior incomplete without necessarily producing a compile error.
