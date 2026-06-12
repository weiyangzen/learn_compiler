# Research: sources/gcc/gcc/rust/backend/rust-compile-stmt.h

## Purpose
Declares the statement-lowering visitor used by the Rust backend to turn HIR statements into GCC trees.

## Important APIs/Data Structures
- `CompileStmt::Compile(HIR::Stmt *stmt, Context *ctx)` is the public facade.
- The class stores one result field, `tree translated`.
- It inherits `HIRCompileBase` privately and `HIR::HIRStmtVisitor` protectively, keeping direct visitor usage internal.

## Control Flow
- Only `visit(HIR::ExprStmt&)` and `visit(HIR::LetStmt&)` are meaningful overrides.
- All other statement or item-like visitor methods are explicit no-ops, which reflects that this class is intentionally narrow and not a generic item compiler.

## Dependencies
- Depends on `rust-compile-base.h` and `rust-hir-visitor.h`.
- Requires HIR statement classes and GCC `tree` support through those includes.

## Integration Points
- Called by expression/block/function compilation when lowering HIR statement lists.
- The narrow API keeps statement lowering separate from item lowering and pattern/type helpers.

## Risks
- The many empty overrides mean new HIR statement forms can compile to nothing if the visitor surface changes without implementation updates.
- Because the class returns a single `tree`, callers must understand which statements produce a meaningful expression tree and which only emit side effects elsewhere.

## Test/Build Signals
- Header-level regressions are mostly visitor interface mismatches.
- Runtime/backend behavior depends almost entirely on the `.cc` implementation of the two supported statement kinds.
