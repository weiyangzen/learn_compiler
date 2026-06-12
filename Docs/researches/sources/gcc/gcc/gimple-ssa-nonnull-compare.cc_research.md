# Research: sources/gcc/gcc/gimple-ssa-nonnull-compare.cc

## Purpose
`gimple-ssa-nonnull-compare.cc` implements the `-Wnonnull-compare` SSA pass. It warns when a function argument declared or inferred as nonnull is compared against null in GIMPLE.

## Important APIs/Data Structures
The core routine is `do_warn_nonnull_compare(function *fun, tree arg)`. It:
- filters to pointer or offset-typed arguments,
- checks `nonnull_arg_p(arg)`,
- gets the argument's SSA default definition with `ssa_default_def`,
- walks all immediate uses of that SSA name,
- recognizes null comparisons in `GIMPLE_COND`, boolean assignments using `EQ_EXPR`/`NE_EXPR`, and ternary `COND_EXPR` comparisons,
- emits `warning_at` unless the warning is suppressed on that statement.

The pass wrapper is `pass_warn_nonnull_compare`, described by `pass_data_warn_nonnull_compare` and exported through `make_pass_warn_nonnull_compare`.

## Control Flow
`pass_warn_nonnull_compare::execute` first checks `fun->static_chain_decl`, then walks all declared arguments of `cfun->decl`, calling `do_warn_nonnull_compare` for each.

Within `do_warn_nonnull_compare`, each immediate use is inspected for one of the supported comparison patterns. When a comparison operand is found, the pass checks:
- `integer_zerop(op)` for pointer arguments,
- `integer_minus_onep(op)` for offset arguments,
- `warning_suppressed_p(stmt, OPT_Wnonnull_compare)` to respect suppression.

If those checks pass, it emits the diagnostic `"%<nonnull%> argument %qD compared to NULL"`.

## Dependencies
The file depends on SSA immediate-use infrastructure, `nonnull_arg_p`, default-def lookup, GIMPLE statement classifiers, diagnostics, and GCC pass plumbing. It requires SSA form but no CFG manipulation.

## Integration Points
This is a dedicated diagnostic pass. Its `gate` is controlled by `warn_nonnull_compare`, and it runs as a `GIMPLE_PASS` requiring `PROP_ssa`. It integrates with general warning suppression and statement source-location handling, including `EXPR_LOC_OR_LOC` for ternary subexpressions.

## Risks
The implementation is pattern-based rather than fully semantic. It only looks at direct comparisons involving the argument default SSA name, so transformed or aliased forms may evade detection. Conversely, it is careful to inspect only specific GIMPLE shapes, which limits false positives but narrows coverage. Offset-type handling via comparison to `-1` is a subtle special case that callers must preserve if extending the pass.

## Test/Build Signals
The main observable signal is emitted diagnostics under `-Wnonnull-compare`. The file has no local tests or dumps, so validation relies on GCC warning tests that exercise the pass.
