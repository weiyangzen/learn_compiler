# Research: sources/gcc/gcc/rust/backend/rust-compile-block.cc

## Purpose
This file lowers HIR block expressions and conditional block forms into GCC block and `if` statements while coordinating scope stacks and optional result temporaries.

## Important APIs/Data Structures
- `CompileBlock::visit(HIR::BlockExpr&)` creates a new GCC block, lowers statements, and optionally assigns the final expression into a supplied result variable.
- `CompileConditionalBlocks::visit(HIR::IfExpr&)` and `visit(HIR::IfExprConseqElse&)` produce GCC `if` statements using lowered condition expressions and nested blocks.
- The implementation depends on `fncontext` from `Context` to find the current function declaration.

## Control Flow
- `CompileBlock::compile()` constructs a visitor, then `visit()`:
- It allocates a backend block with the current function and enclosing scope.
- It pushes that block into `Context`, lowers each statement with `CompileStmt::Compile`, and emits them as void statements.
- If the block has a tail expression, it lowers it with `CompileExpr::Compile` and assigns it into `result` when one exists; otherwise unit is assigned for value-required empty blocks.
- It pops the block from `Context` and returns the resulting `BIND_EXPR`.
- `CompileConditionalBlocks` lowers the condition, then the then-block, and in the `else` case creates an explicit else block, lowers the nested expression-with-block, and wraps both branches in `Backend::if_statement`.

## Dependencies
- Uses `rust-compile-stmt.h`, `rust-compile-expr.h`, and `rust-hir-expr.h`.
- Relies on `Backend::block`, `Backend::assignment_statement`, and `Backend::if_statement`.
- Uses `Context` block-stack APIs to accumulate statements inside the correct scope.

## Integration Points
- Called from expression lowering when a block or conditional is used in either statement position or value position.
- Coordinates with `CompileExprWithBlock` so `else if` / `else { ... }` style forms share the same block-result protocol.

## Risks
- The file assumes an active function context (`ctx->peek_fn()`), so misuse outside function lowering would fail.
- `IfExprConseqElse` uses a placeholder `FIXME` end location for the else block, which can affect debug/source mapping quality.
- Result passing is assignment-based, so type/coercion mismatches must already be handled by higher layers.

## Test/Build Signals
- The implementation uses GCC `BIND_EXPR` expectations and asserts block shapes indirectly through consumers.
- Presence of a `FIXME` around else-block locations indicates incomplete source-location fidelity.
- Correct behavior should surface in tests covering expression-valued blocks, empty blocks, and nested conditional expressions.
