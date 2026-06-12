# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-stmt.h

## Purpose
This header defines the HIR statement hierarchy for the GCC Rust frontend. It covers the abstract `Stmt` base plus concrete empty, `let`, and expression statements.

## Important APIs/Data Structures
`Stmt` derives from `Node` and `FullVisitable`, exposes `clone_stmt`, `to_string`, `accept_vis(HIRStmtVisitor&)`, `get_locus`, `is_unit_check_needed`, `get_mappings`, and `is_item`.
`EmptyStmt` is the semicolon-only statement node.
`LetStmt` stores outer attributes, a binding/destructuring `Pattern`, optional type annotation, optional initializer expression, optional diverging `else` expression, and location.
`ExprStmt` stores an owned expression, location, and `must_be_unit` flag for contexts where the statement must type-check as `()`.

## Control Flow
This header defines the polymorphic control surface for statements. Consumers work through `clone_stmt`, `accept_vis`, and the optional-field predicates on `LetStmt`. `ExprStmt::is_unit_check_needed` feeds later type-checking logic, while `is_item` distinguishes statement nodes from top-level items that share some visitor interfaces elsewhere in the HIR.

## Dependencies
The header includes `rust-hir.h`, `rust-hir-path.h`, `rust-hir-expr.h`, and `rust-system.h`. Through those it depends on the broader HIR node, pattern, expression, type, and attribute infrastructure.

## Integration Points
`BlockExpr` traversal in the default visitor walks vectors of `Stmt` declared here.
`LetStmt` integrates pattern, expression, type, and attribute subgraphs in one node, making it a convergence point for binding analysis, type checking, and diagnostics.
`HIRStmtVisitor` and `HIRFullVisitor` consume these statement classes through `accept_vis`.

## Risks
`LetStmt` mixes several optional owned children, so consistency between `has_*` predicates and getter assertions matters.
`Stmt` is also used in contexts where some item-like nodes participate in statement visitors, so `is_item` must remain reliable for downstream consumers.
Any new statement form must be added to both the class hierarchy and the visitor interfaces to avoid traversal blind spots.

## Test/Build Signals
No direct tests are defined here. Build-time validation comes from visitor compilation and from any code that clones blocks or performs unit-type statement checks.
The presence of `must_be_unit` is a signal that this header is part of later semantic enforcement, not just syntax storage.
