# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-stmt.cc

## Purpose
This implementation file provides the out-of-line constructors and deep-copy assignment logic for HIR statement nodes, specifically `LetStmt` and `ExprStmt`.

## Important APIs/Data Structures
`LetStmt::LetStmt` captures the pattern, optional initializer, optional diverging `else`, optional type annotation, outer attributes, and source location.
`LetStmt` copy construction and assignment clone owned `Pattern`, `Expr`, and `Type` children, using `tl::optional<std::unique_ptr<...>>` for optional ownership.
`ExprStmt::ExprStmt` captures the owned expression and the `must_be_unit` flag used by later semantic checks.
`ExprStmt` copy/assignment clone the underlying expression node.

## Control Flow
The file is about ownership-preserving copy flow rather than algorithmic flow. Copy constructors inspect each optional field and clone only when present. Assignment operators replace current owned state with cloned children from the source object and explicitly reset missing optionals to `nullptr` or `tl::nullopt`.
The `must_be_unit` flag is established at construction time and later queried through the header API.

## Dependencies
The file depends on `rust-hir-stmt.h` for declarations, `optional.h` for `tl::optional`, and `rust-system.h` for common runtime macros and location support.

## Integration Points
These implementations back the polymorphic `clone_stmt` surface from the statement hierarchy.
Any pass that copies HIR blocks or statements relies on these deep-copy semantics to avoid aliasing child expressions, types, or patterns across two statement trees.
Visitor traversal uses the structures initialized here, especially the presence or absence of `init_expr`, `else_expr`, and `type`.

## Risks
The correctness of `LetStmt` depends on careful handling of optional unique pointers; mixing `tl::nullopt` and `nullptr` makes the code easy to misuse if later refactored.
`ExprStmt` copy assignment does not copy `must_be_unit` in this file, which looks intentional only if the base-generated copy already covers it elsewhere; if not, that is a semantic drift risk.
Any missing null guard in these copy paths would cause clone-time crashes on error-state statements.

## Test/Build Signals
There are no direct tests in this file. Build signals include successful compilation of statement cloning call sites and any semantic pass that duplicates HIR nodes.
The explicit clone-heavy implementation suggests ownership regressions would likely surface during block copying or visitor traversal rather than at parse time.
