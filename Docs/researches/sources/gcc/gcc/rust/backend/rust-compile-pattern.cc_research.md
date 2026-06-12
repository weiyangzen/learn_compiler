# Research: sources/gcc/gcc/rust/backend/rust-compile-pattern.cc

## Purpose
Implements backend lowering for Rust HIR patterns after type resolution. The file splits pattern work into three passes: `CompilePatternCheckExpr` builds boolean match predicates, `CompilePatternBindings` maps matched subexpressions into pattern bindings, and `CompilePatternLet` emits initialization statements for `let` destructuring.

## Important APIs/Data Structures
- `CompilePatternCheckExpr::Compile(pattern, match_scrutinee_expr, ctx)` returns a GCC `tree` boolean expression for `match` arm filtering.
- `CompilePatternBindings::Compile(pattern, match_scrutinee_expr, ctx)` records matched lvalues/rvalues into `Context` via `insert_pattern_binding`.
- `CompilePatternLet::Compile(pattern, init_expr, ty, rval_locus, ctx)` emits statements for `let` pattern initialization.
- `TyTy::ADTType`, `TyTy::VariantDef`, `TyTy::TupleType`, `TyTy::ArrayType`, `TyTy::ConstValueType` drive field layout and capacity logic.
- Backend helpers such as `struct_field_expression`, `comparison_expression`, `array_index_expression`, `slice_index_expression`, `arithmetic_or_logical_expression`, `init_statement`, and `temporary_variable` are the main codegen surface.

## Control Flow
- Path, literal, range, tuple, struct, tuple-struct, slice, identifier, reference, and alternation patterns are handled by explicit visitor overrides.
- Enum pattern checks first compare the scrutinee discriminant, then descend into payload fields. Non-enum ADTs skip the discriminant branch and inspect fields directly.
- Slice patterns branch on scrutinee type: fixed arrays use compile-time capacities, DST references use runtime `len` checks, and direct non-reference slices currently raise `rust_sorry_at`.
- Binding generation mirrors the same structural descent, but instead of boolean trees it computes access paths and stores them in `Context`.
- `let` destructuring allocates temporaries when tuple patterns may bind by reference, then recursively initializes each subpattern from field projections.

## Dependencies
- Uses `rust-compile-expr.h` to lower literals and discriminant expressions.
- Uses `rust-compile-resolve-path.h` for range bounds that resolve through named constants.
- Uses `rust-compile-type.h` for unit and tuple-related type lowering during `let` emission.
- Relies heavily on type context lookups from `ctx->get_tyctx()` and node/hir mappings from `Context`.
- Pulls constexpr folding through `fold_expr` and wide-int helpers for range and array-size reasoning.

## Integration Points
- `CompileStmt::visit(HIR::LetStmt&)` delegates destructuring setup and initialization here.
- Match lowering can reuse `CompilePatternCheckExpr` plus `CompilePatternBindings` to gate an arm and then expose bound names.
- Path expressions compiled later by `ResolvePathRef` can resolve names inserted here with `insert_pattern_binding`.
- ADT layout assumptions must stay synchronized with `TyTyResolveCompile::visit(const TyTy::ADTType&)`, especially the enum layout `{discriminant, payload union}` and tuple field naming.

## Risks
- The file assumes many invariants with `rust_assert`, so mismatches between type checking and backend layout become hard compiler failures.
- Slice pattern support is incomplete for non-reference slices, which leaves a deliberate backend gap.
- Enum handling is layout-sensitive: field index `0` is assumed to be the discriminant and field `1` the payload union.
- `CompilePatternLet` only supports identifier, wildcard, and tuple patterns; the header advertises `rust_sorry_at` for the rest, so frontend acceptance beyond that will fail late.
- Range validation emits `E0579` but still continues building comparison trees, so later stages must tolerate earlier diagnostics.

## Test/Build Signals
- Strong use of `rust_assert`, `rust_error_at`, `rust_sorry_at`, and `rust_unreachable` indicates this file is validated primarily through compiler self-checks and frontend tests.
- Good target tests are enum destructuring, tuple rest patterns, slice patterns with dynamic lengths, reference bindings, and failing range bounds.
- Breakage here will usually surface as malformed GCC trees, assertion failures, or incorrect match-arm filtering rather than link-time errors.
