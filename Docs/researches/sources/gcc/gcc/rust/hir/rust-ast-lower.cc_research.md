# Research: sources/gcc/gcc/rust/hir/rust-ast-lower.cc

## Purpose
Provides the top-level AST-to-HIR lowering entry point for a Rust crate and implements several shared lowering routines that do not live in narrower item/expression/block files. In this file, those routines include visibility translation, crate assembly, block lowering, `if`/`if let` desugaring, match lowering, path lowering in expressions, qualified expression paths, struct expression field lowering, and closure parameter lowering.

## Important APIs/Data Structures
- `translate_visibility(const AST::Visibility&)`: converts parsed visibility forms into `HIR::Visibility`, including restricted visibilities via lowered simple paths.
- `ASTLowering::Resolve(AST::Crate&)`: public entry point returning `std::unique_ptr<HIR::Crate>`.
- `ASTLowering::go()`: iterates crate items, lowers each through `ASTLoweringItem::translate`, then builds `HIR::Crate`.
- `ASTLoweringBlock::visit(AST::BlockExpr&)`: lowers statement lists and optional tail expressions into `HIR::BlockExpr`, tracking reachability.
- `ASTLoweringIfBlock` and `ASTLoweringIfLetBlock`: lower `if` and `if let`; the latter desugars to `HIR::MatchExpr`.
- `ASTLoweringExprWithBlock::visit(AST::WhileLoopExpr&)` and `visit(AST::MatchExpr&)`: block-bearing expression lowering hooks defined in this compilation unit.
- `ASTLowerPathInExpression` and `ASTLowerQualPathInExpression`: lower expression paths into `HIR::PathInExpression` or `HIR::QualifiedPathInExpression`.
- `ASTLoweringBase::lower_closure_param(AST::ClosureParam&)`: helper that packages pattern, optional type, locus, and outer attrs into `HIR::ClosureParam`.

## Control Flow
- Crate lowering starts in `Resolve`, constructs an `ASTLowering` instance, and delegates to `go()`.
- `go()`:
  - iterates `astCrate.items`;
  - lowers each item via `ASTLoweringItem::translate`;
  - skips null translations;
  - constructs a crate-level `Analysis::NodeMapping`;
  - returns a `HIR::Crate` with lowered items and inherited inner attributes.
- Block lowering performs semantic checks during construction:
  - rejects any still-unexpanded macro-invocation statements with `rust_fatal_error`;
  - tracks whether a previous statement terminated control flow;
  - emits warnings for unreachable later statements or tail expressions;
  - lowers the tail expression separately and marks `tail_reachable`.
- Plain `if` lowering builds `HIR::IfExpr` or `HIR::IfExprConseqElse`, while propagating termination only when both branches terminate.
- `ASTLoweringIfLetBlock::desugar_iflet(...)` rewrites `if let` into match form:
  - lowers the scrutinee as `branch_value`;
  - clones the pattern into a `HIR::MatchArm`;
  - lowers the success block as the first arm body;
  - synthesizes a wildcard arm for the `else`/unit case.
- `visit(AST::IfLetExpr&)` and `visit(AST::IfLetExprConseqElse&)` wrap that helper and return a `HIR::MatchExpr`.
- Match lowering iterates AST match cases, lowering body expressions, optional guards, and patterns into `HIR::MatchCase` values.
- Path lowering in expressions distinguishes lang items from ordinary segment lists, lowering each segment with `lower_path_expr_seg` and registering segment mappings.

## Dependencies
- Pulls in nearly every specialized lowering header: items, statements, expressions, blocks, types, patterns, and struct-field expressions.
- Uses HIR expression/item classes from `rust-hir-expr.h` and AST expression types from `rust-expr.h`.
- Relies on `Analysis::Mappings` from the base lowering layer for id allocation.
- Reuses shared helpers defined elsewhere in `ASTLoweringBase`, such as `lower_loop_label`, `lower_qual_path_type`, and `lower_path_expr_seg`.

## Integration Points
- Serves as the orchestration layer tying specialized lowerers together into a crate-level pipeline.
- Feeds HIR nodes with `NodeMapping` metadata consumed later by name resolution, type checking, diagnostics, and HIR dumping.
- `translate_visibility` is reused by item lowering when constructing visible HIR items.
- `if let` desugaring into `HIR::MatchExpr` means downstream analyses need only handle the normalized HIR match form rather than a separate HIR `if let` node here.
- Path segment mapping insertion links expression-path pieces into the global HIR map for later lookups.

## Risks
- The file mixes implementations for several logical components, so changes can accidentally affect unrelated lowering paths.
- Macro invocations inside blocks are treated as a hard pipeline violation rather than recoverable input, which is correct only if macro expansion has fully run.
- Reachability is approximated through `terminated` booleans; if a nested lowerer under-reports termination, unreachable warnings become inaccurate.
- `if let` support explicitly excludes unstable chained forms and asserts a single pattern, so future parser changes could break assumptions if not synchronized.
- The same AST node id is reused for synthesized wildcard/default match arms, which may complicate diagnostics or mapping uniqueness expectations.

## Test/Build Signals
- This file emits both fatal errors and warnings, so compiler tests can validate expansion invariants and unreachable-code diagnostics through observable messages.
- Successful lowering depends on non-null results from specialized lowerers; null items are intentionally skipped at crate assembly.
- The explicit desugaring comments document intended normalization and are strong indicators for regression tests around `if let`, `while`, and `match`.
- Path-lowering code inserts segment mappings, so downstream map-based tests should confirm those segments remain addressable after lowering.
