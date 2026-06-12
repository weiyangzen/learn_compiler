# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-bir-builder-lazyboolexpr.h

## Purpose
- Implements specialized lowering for short-circuiting boolean expressions, which need dedicated CFG handling beyond ordinary binary operators.
- Preserves lazy evaluation semantics in BIR so later liveness and borrow analysis see the correct control flow.

## Important APIs/Data Structures
- `LazyBooleanExprBuilder` inherits from `AbstractExprBuilder`.
- `short_circuit_bb` stores the basic block reached when evaluation can terminate early.
- `build(HIR::LazyBooleanExpr&)` is the entry point that allocates a result place, creates short-circuit and final blocks, and returns the resulting `PlaceId`.
- Specialized overrides exist only for `HIR::LazyBooleanExpr` and `HIR::GroupedExpr`; all other expression kinds mostly delegate to `ExprStmtBuilder`.

## Control Flow
- `build()` allocates or reuses a destination place, lowers the lazy expression, then emits:
- a normal path assigning the evaluated result,
- a short-circuit block assigning the default constant result,
- and a final join block.
- The `visit(HIR::LazyBooleanExpr&)` override lowers the left-hand side, emits a switch on its moved value, branches to `short_circuit_bb` when short-circuiting applies, and otherwise continues into a new block that evaluates the right-hand side.
- Delegated overrides let nested non-lazy expressions reuse the normal expression lowering pipeline.

## Dependencies
- Includes `rust-bir-builder-internal.h`, `rust-bir-builder-expr-stmt.h`, and `rust-hir-expr.h`.
- Depends on the BIR statement and place helpers inherited from `AbstractExprBuilder`.

## Integration Points
- Called from `ExprStmtBuilder::visit(HIR::LazyBooleanExpr&)`.
- Produces BIR CFG structure that downstream dump and fact-collection passes must respect for correct borrow/liveness semantics.

## Risks
- The header does not distinguish `&&` from `||` explicitly in the shown logic; that distinction must already be encoded in expression form or constant choice elsewhere, so this area deserves careful review during semantic changes.
- Many node kinds delegate silently to `ExprStmtBuilder`, which is pragmatic but can obscure whether lazy-context-specific behavior is ever needed for a newly added expression kind.
- Some constructs are marked `rust_unreachable`, so misuse outside expected contexts will fail hard.

## Test/Build Signals
- The specialized builder exists because ordinary binary lowering is insufficient, which is itself a signal that short-circuit semantics matter to borrow checking.
- Compile success against the HIR visitor interface and BIR CFG helpers is the main local build signal.
