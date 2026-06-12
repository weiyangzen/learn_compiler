# Research: sources/gcc/gcc/rust/ast/rust-desugar-while-let.cc

## Purpose
`rust-desugar-while-let.cc` rewrites `while let` loop AST nodes into a primitive `loop` containing a `match` on the scrutinee. This converts pattern-guarded looping syntax into ordinary looping plus branching.

## Important APIs/Data Structures
The main work happens in `DesugarWhileLet::desugar(WhileLetLoopExpr &)`. The nested `DesugarCtx` provides an `AST::Builder`, source location, `make_break_arm()`, and `make_continue_arm(...)`.

The generated structure uses `MatchCase`, wildcard patterns, cloned user patterns, cloned loop bodies, `BreakExpr`, and a final `LoopExpr` holding one statementified `MatchExpr`.

## Control Flow
`go(std::unique_ptr<Expr> &ptr)` asserts the input is a loop of kind `WhileLet`, casts it to `WhileLetLoopExpr`, calls `desugar`, and replaces the original pointer.

Inside `desugar`, the implementation clones the user pattern, loop body, and scrutinee. It then builds two match arms: one arm executes the original body when the pattern matches, and the wildcard arm breaks otherwise. That match expression becomes the only statement inside a generated `loop`.

The resulting control flow is the standard `while let` lowering: keep looping while the pattern matches, exit on the first mismatch.

## Dependencies
The file depends on `rust-desugar-while-let.h`, `rust-ast-builder.h`, `rust-ast.h`, `rust-expr.h`, `rust-hir-map.h`, `rust-path.h`, `rust-pattern.h`, and `rust-stmt.h`. The builder API is again the main construction tool for replacement AST nodes.

## Integration Points
This pass plugs into AST normalization before later analyses that prefer explicit `loop` and `match` structures. It also creates no extra external lang-item requirements, unlike the `for` desugar, making it a simpler syntactic normalization.

## Risks
As with the other expression-local rewrites, the pass mutates the owning `std::unique_ptr<Expr>` in place. Any external references to the original `WhileLetLoopExpr` become invalid after the call.

The scrutinee is cloned directly into the generated match inside the loop body. That is the intended semantics for `while let`, but it means any future optimization or caching layer must preserve reevaluation on each iteration rather than hoisting the scrutinee accidentally.

## Test/Build Signals
Important tests are `while let` loops with complex patterns, side-effecting scrutinees, and bodies that mutate state used by subsequent scrutinee evaluations. Since the wildcard arm breaks, tests should also confirm that non-matching values terminate the loop exactly once.

Structural validation comes from the kind assertions at entry. Semantic confidence depends on downstream success of the generated `loop` plus `match` form.
