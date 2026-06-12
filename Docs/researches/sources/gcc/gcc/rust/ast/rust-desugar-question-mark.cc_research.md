# Research: sources/gcc/gcc/rust/ast/rust-desugar-question-mark.cc

## Purpose
`rust-desugar-question-mark.cc` lowers the `?` operator from `ErrorPropagationExpr` into an explicit `match` over the `Try` protocol, expressed through lang-item-backed paths. This normalizes early-return behavior into ordinary AST control flow.

## Important APIs/Data Structures
The pass entrypoint is `DesugarQuestionMark::go(std::unique_ptr<Expr> &ptr)`. The actual expansion is produced by `DesugarQuestionMark::desugar(ErrorPropagationExpr &)`.

The file also defines local helpers `make_match_arm()`, `ok_case(Builder &)`, and `err_case(Builder &)`. These helpers construct `MatchArm` and `MatchCase` objects using `TupleStructPattern`, `PathInExpression`, `ReturnExpr`, and builder-generated identifiers.

The rewrite depends on lang items `TRY_INTO_RESULT`, `RESULT_OK`, `RESULT_ERR`, `TRY_FROM_ERROR`, and `FROM_FROM`.

## Control Flow
`go()` asserts the incoming expression kind is `ErrorPropagation`, casts it, calls `desugar`, and replaces the original node pointer.

`desugar()` constructs `Try::into_result(<expr>)`, then builds a `match` with two arms. The `Ok(val)` arm yields `val`. The `Err(err)` arm returns `Try::from_error(From::from(err))`. The final AST result is a `MatchExpr` that directly replaces the original `?` expression.

The file contains an explicit TODO for try-block interaction: the current error arm always emits an enclosing-function `return`, not a break to an enclosing try-block label.

## Dependencies
The implementation depends on `rust-desugar-question-mark.h` and `rust-ast-builder.h`. Through the builder and AST types, it also relies on match expressions, tuple-struct patterns, return expressions, and lang-item path construction.

## Integration Points
This pass integrates with earlier lang-item collection and later semantic analysis. It expects the `Try`, `Result`, and `From` lang items to be resolvable, and it rewrites surface syntax into a form that later passes can type-check and lower uniformly.

It also interacts conceptually with `try` blocks, though the current implementation only partially accounts for that relationship.

## Risks
The main semantic risk is the noted try-block gap. Inside an enclosing `try {}`, `?` should not necessarily return from the outer function, but the current implementation always emits a `return`. That means the pass is correct only for the simpler non-try-block case.

The generated binding names `val` and `err` are not namespaced beyond pattern scope. They are usually safe inside generated match arms, but any future hygiene-sensitive transformations should treat them carefully.

## Test/Build Signals
Important tests are plain `?` in function bodies, propagation through types using the `Try` and `From` traits, and negative tests around unsupported try-block nesting. Since the implementation is lang-item-driven, build/test coverage should confirm those lang items are present and resolved.

The entrypoint has a kind assertion, but most correctness is semantic rather than structural. The strongest signal is successful downstream type checking and control-flow behavior of desugared `?` expressions.
