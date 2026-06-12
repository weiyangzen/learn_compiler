# Research: sources/gcc/gcc/rust/checks/errors/rust-hir-pattern-analysis.cc

## Purpose
Implements Rust-GCC’s HIR pattern analysis pass for `match` exhaustiveness/usefulness, plus the `PatternChecker` traversal that invokes that analysis when match expressions are encountered.

## Important APIs/data structures
- `PatternChecker::go(HIR::Crate&)` performs a whole-crate HIR walk and logs pass start/finish through `rust_debug`.
- `check_match_usefulness(Resolver::TypeCheckContext*, TyTy::BaseType*, HIR::MatchExpr&)` is the main exported analysis entry point.
- `Constructor` abstracts pattern heads as `STRUCT`, `VARIANT`, `INT_RANGE`, `WILDCARD`, or `REFERENCE`.
- `DeconstructedPat`, `PatOrWild`, `PatStack`, `MatrixRow`, `PlaceInfo`, `Matrix`, `MatchArm`, `WitnessPat`, and `WitnessMatrix` form a Rustc-style pattern-matrix representation for recursive exhaustiveness checking.
- `lower_pattern`, `lower_tuple_pattern`, `lower_struct_pattern`, and `lower_arm` translate HIR patterns and scrutinee types into the matrix representation.
- `compute_exhaustiveness_and_usefulness(...)` is the recursive core over specialized matrices.
- `emit_exhaustiveness_error(...)` turns witness patterns into the final user diagnostic.

## Control flow
The file has two layers of control flow.

The first layer is `PatternChecker`, which behaves like a mostly structural HIR visitor:
- Most expression/item visitors recurse into child expressions or do nothing.
- When a `HIR::MatchExpr` is visited, the checker traverses the scrutinee and arm expressions and, in the omitted middle section of the file, uses type context to trigger `check_match_usefulness` for the scrutinee type and match node.

The second layer is the actual pattern algorithm:
- `check_match_usefulness` lowers each arm pattern into a one-column `Matrix` with one `PlaceInfo` for the scrutinee type.
- `compute_exhaustiveness_and_usefulness` handles three cases:
  - no rows: returns a unit witness, meaning some input is uncovered;
  - no columns: returns empty witness, meaning the branch space is exhausted;
  - otherwise: compute present/missing constructors for the first column, specialize the matrix for each constructor, recurse, then rebuild witnesses with `WitnessMatrix::apply_constructor`.
- `split_constructors` derives the constructor universe from `TyTy::ADTType`; enums produce one constructor per variant, structs/tuple structs produce a single `STRUCT` constructor.
- `Matrix::specialize` rewrites rows whose head patterns are covered by the active constructor and prepends the constructor’s subfields to the remaining pattern stack.
- `emit_exhaustiveness_error` formats each witness stack into a source-facing “non-exhaustive patterns: ... not covered” error.

## Dependencies
- HIR node classes and full declarations.
- `Resolver::TypeCheckContext` and `TyTy::*` types for scrutinee typing, ADT inspection, variant lookup, and field-type access.
- Immutable name-resolution context and `Analysis::Mappings` for path/variant resolution during lowering and visitor traversal.
- Diagnostics via `rust_error_at`, `rust_debug`, and `rust_assert`.
- Standard-library set algorithms such as `std::set_difference`.

## Integration points
- Sits after type checking: exhaustiveness computation depends on `TyTy::ADTType`, variant definitions, and field types.
- Consumes HIR match syntax after pattern lowering from AST but before later code generation stages.
- Shares the same visitor pipeline style as other semantic error passes in `checks/errors`.
- Its witness formatting relies on `TyTy::VariantDef` and ADT identifiers, so it integrates directly with the type system’s canonical naming.

## Risks
- Large parts of Rust pattern space are intentionally unimplemented and treated as wildcard: path patterns, reference patterns, tuples, slices, alternations, literals, ranges, and grouped patterns. That makes the pass conservative for exhaustiveness and likely misses unreachable-arm/usefulness diagnostics.
- `Constructor::REFERENCE` and `INT_RANGE` exist in the model but several paths still `rust_unreachable()`, showing partial design without full execution support.
- Unions are not supported in `PlaceInfo::specialize`.
- `compute_exhaustiveness_and_usefulness` has a TODO for usefulness; current behavior is focused on exhaustiveness witnesses, not redundant arm detection.
- `PatOrWild::get_pat()` asserts presence even though the type wraps `optional`; interface misuse would be fatal.
- Several debug and assertion-heavy paths assume prior typing/resolution is perfect, so malformed intermediate state will crash rather than degrade gracefully.

## Test/build signals
- Diagnostic anchor is the exact message `non-exhaustive patterns: %s not covered`.
- The file’s heavy use of `TyTy::ADTType`, `VariantDef`, and `lookup_variant_definition` implies tests should cover enum variants, tuple structs, and struct patterns end-to-end through type checking.
- TODOs suggest missing regression coverage for literals/ranges/references/slices and for usefulness diagnostics on unreachable arms.
- Extensive `rust_debug` output provides useful build-time instrumentation for recursive-matrix behavior when debugging failing pattern-analysis tests.
