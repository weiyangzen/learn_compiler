# Research: sources/gcc/gcc/rust/checks/lints/unused/rust-unused-checker.cc

## Purpose
Implements an HIR-level unused-value/style checker that emits warnings for unused variables, unused `mut`, unused assignments, unused labels, trailing semicolons, and non-snake-case names for variables, functions, modules, and lifetimes.

## Important APIs/data structures
- `UnusedChecker::go(HIR::Crate&)` orchestrates a two-pass design: run `UnusedCollector` first, then visit HIR again to emit warnings.
- `UnusedContext unused_context` stores usage/assignment/mutability/label facts collected in the first pass.
- `is_snake_case(Identifier)` is a local helper using `ISLOWER`, `ISDIGIT`, and `_`.
- Visitor overrides cover constants, statics, patterns, assignments, empty statements, functions, modules, lifetimes, and loop labels.
- Warning option used throughout is `OPT_Wunused_variable`.

## Control flow
- `go` constructs an `UnusedCollector`, feeds it the crate to populate `unused_context`, then performs the second pass by visiting every top-level item.
- `visit(ConstantItem)` and `visit(StaticItem)` warn when the item HIR id was never marked used and the name does not start with `_`.
- `visit(StaticItem)` also checks uppercase naming.
- `visit(IdentifierPattern)` and `visit(StructPatternFieldIdent)` warn for:
  - unused variable;
  - unused `mut`;
  - non-snake-case naming (identifier patterns only).
- `visit(AssignmentExpr)` resolves the LHS definition id and warns if the assignment instance recorded by the collector still appears unused.
- `visit(EmptyStmt)` warns on unnecessary trailing semicolons.
- `visit(Function)`, `visit(Module)`, and `visit(LifetimeParam)` lint snake_case style and then recurse.
- `visit_loop_label` warns on labels never referenced by `break`/`continue`.

## Dependencies
- HIR expression/item/generic-param APIs.
- `UnusedCollector` and `UnusedContext`.
- Immutable name-resolution context plus `Analysis::Mappings`.
- `options.h` and `rust-keyword-values.h` for warning option IDs and the `self` keyword constant.

## Integration points
- Depends on the first-pass collector to interpret actual use/assignment activity before emitting diagnostics.
- Lives entirely at HIR level, unlike `rust-lint-unused-var.cc`, so it fits earlier in the semantic pipeline.
- Style warnings are co-located with unused warnings, making this pass a mixed semantic/style lint stage.

## Risks
- Assignment diagnostics depend on collector bookkeeping by HIR ids; unusual lvalue forms may not map cleanly.
- `TraitItemFunc` checking is TODO, so derived/default trait methods are not covered.
- All diagnostics share `OPT_Wunused_variable`, which may limit finer-grained warning control.
- `StructPatternFieldIdent` does not enforce snake_case, unlike `IdentifierPattern`.

## Test/build signals
- Stable messages include `unused variable`, `unused mut`, `unused assignment`, `unused label`, `unnecessary trailing semicolons`, and `should have a snake case name`.
- Two-pass behavior should be tested with reads after assignment, reassignments overwritten before read, mutable bindings never mutated, and labels both used and unused.
