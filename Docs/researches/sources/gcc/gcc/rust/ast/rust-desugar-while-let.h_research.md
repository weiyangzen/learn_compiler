# Research: sources/gcc/gcc/rust/ast/rust-desugar-while-let.h

## Purpose
`rust-desugar-while-let.h` declares the AST normalization pass that lowers `while let` syntax into primitive loop-and-match constructs.

## Important APIs/Data Structures
The public API is `DesugarWhileLet::go(std::unique_ptr<Expr> &ptr)`. Internally, the class declares a private constructor, a nested `DesugarCtx`, and `desugar(WhileLetLoopExpr &)`.

`DesugarCtx` packages an `AST::Builder`, source location, and helper methods for constructing the break and continue match arms used in the rewrite.

## Control Flow
The comments document the exact expansion: `while let <pat> = <expr> <body>` becomes `loop { match <expr> { <pat> => <body>, _ => break } }`. The pass is expression-scoped and replaces the provided `Expr` pointer with the generated loop form.

## Dependencies
The header includes `rust-ast-builder.h` and `rust-expr.h`, reflecting that the pass constructs new AST nodes programmatically and operates only on expression objects.

## Integration Points
This pass fits into the same normalization stage as the `for`, `?`, and `try` desugars. Downstream analyses benefit because they no longer need special-case handling for `while let` once the AST has been rewritten.

## Risks
The rewrite shape is simple, but it bakes a specific strategy into the AST pipeline. Any future desire to preserve `while let` longer for diagnostics or pattern-specific analysis would need either delayed scheduling or a different representation.

## Test/Build Signals
Build-time checks are limited to correct linkage with the builder and expression classes. Runtime tests should verify that the produced `loop` plus `match` form preserves repeated scrutinee evaluation and exits correctly on pattern mismatch.
