# Research: sources/gcc/gcc/rust/checks/errors/rust-readonly-check.cc

## Purpose
Implements a targeted HIR pass that rejects writes to immutable variables, constants, immutable statics, immutable references, and other read-only lvalues.

## Important APIs/data structures
- `ReadonlyChecker::go(Crate&)` iterates the crate’s top-level items.
- `StackedContexts<HirId> mutable_context` tracks whether traversal is currently examining the left-hand side of an assignment-like write.
- File-scope `static std::set<HirId> already_assigned_variables` remembers variables that have already received their initial assignment.
- `visit(AssignmentExpr&)` enters mutable-context around the LHS only, then visits it to validate writability.
- `visit(PathInExpression&)` resolves the path and checks whether it denotes an immutable local, static, or constant.
- `collect_assignment`, `collect_assignment_identifier`, and `collect_assignment_tuple` record let-bindings that count as initialization.
- `check_variable(...)` uses type information and pattern mutability to reject reassignment of immutable locals.
- `is_mutable_type(TyTy::BaseType*)` currently recognizes only mutable references and mutable raw pointers as mutable lvalues by type.

## Control flow
The pass is strongly centered on assignment validation:
- `go` visits each crate item with a `DefaultHIRVisitor` subclass.
- On `AssignmentExpr`, only the LHS is visited under `mutable_context`; the RHS is irrelevant for readonly errors here.
- `visit(PathInExpression)` early-outs unless inside mutable-context. When active, it resolves the path through immutable name resolution and HIR mappings, then:
  - if it maps to an identifier pattern, `check_variable` decides whether the local is mutable or being illegally reassigned;
  - if it maps to a `StaticItem`, non-`mut` statics are rejected;
  - if it maps to a `ConstantItem`, assignment is always rejected.
- `visit(FieldAccessExpr)`, `visit(TupleIndexExpr)`, and `visit(ArrayIndexExpr)` recurse into their base expressions under mutable-context, effectively tracing through projections to the actual storage root.
- `visit(DereferenceExpr)` checks the type of the pointee expression and rejects writes through immutable refs/pointers.
- `visit(LetStmt)` records which pattern-bound names already have an initializer, so later writes can be treated as reassignment instead of initialization.

## Dependencies
- HIR expression, node, map, path, and pattern APIs.
- Immutable name-resolution context plus `Analysis::Mappings` for resolution from expression path to defining HIR node.
- `Resolver::TypeCheckContext` and `TyTy` for mutability-by-type checks.
- Diagnostics via `rust_error_at`.

## Integration points
- Assumes name resolution and type checking have already populated lookup tables for expressions and patterns.
- Complements borrow/type checking with a simple front-end mutability rule pass rather than trying to embed the logic into assignment lowering.
- Uses pattern nodes from let-statements, so it is sensitive to how variable bindings are represented in HIR.

## Risks
- `already_assigned_variables` is file-scope static state, not instance state; repeated runs in one process could accumulate stale data unless the process model guarantees single-pass use.
- Only tuple and identifier patterns are handled for assignment collection; other destructuring patterns are ignored.
- `TupleExpr` assignment checking is left as `TODO`, so tuple-structured lvalues may be under-validated.
- `is_mutable_type` only checks ref/pointer types; other writable projections rely entirely on chasing back to a mutable binding.
- There is no explicit handling for compound assignment or increment/decrement even though the enum `lvalue_use` suggests planned expansion.

## Test/build signals
- Core diagnostics to test are `assignment of read-only variable '%s'` and `assignment of read-only location`.
- The pass should be exercised with immutable locals initialized in `let`, immutable statics, constants, field/index projections, and dereference writes through `&T` versus `&mut T`.
- The static-state design suggests repeated-pass or multi-crate test harnesses could reveal leakage if the front end reuses the same process.
