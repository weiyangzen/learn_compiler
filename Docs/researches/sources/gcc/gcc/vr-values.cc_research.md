# Research: sources/gcc/gcc/vr-values.cc

## Purpose
`vr-values.cc` implements GCC middle-end simplification helpers that consume `range_query` information and rewrite GIMPLE when value ranges make behavior provable. The central class is `simplify_using_ranges`, which folds conditions, prunes switch edges, simplifies arithmetic, removes redundant conversions, and lowers overflow-checking internal calls.

## Important APIs/data structures
- `simplify_using_ranges`: stateful helper with a `range_query *query`, deferred CFG cleanup vectors, and an optional not-executable edge flag.
- `simplify_using_ranges::simplify(gimple_stmt_iterator *)`: main dispatcher for per-statement rewriting.
- `simplify_using_ranges::fold_cond`, `simplify_cond_using_ranges_1`, `simplify_compare_assign_using_ranges_1`: condition folding and comparison narrowing.
- `simplify_div_or_mod_using_ranges`, `simplify_abs_using_ranges`, `simplify_bit_ops_using_ranges`, `simplify_min_or_max_using_ranges`, `simplify_float_conversion_using_ranges`, `simplify_internal_call_using_ranges`: specialized transforms keyed by RHS opcode or internal function.
- `range_of_var_in_loop(vrange &, tree, loop *, gimple *, range_query *)`: computes loop-local ranges from scalar evolution.
- `range_fits_type_p(const irange *, unsigned, signop)`: checks whether a proven range survives narrowing/sign changes.
- Internal helpers: `check_for_binary_op_overflow`, `get_scev_info`, `induction_variable_may_overflow_p`, `test_for_singularity`, `simplify_conversion_using_ranges`.
- Deferred mutation structures:
  - `vec<edge> to_remove_edges`
  - `vec<switch_update> to_update_switch_stmts`
  - `vec<edge> m_flag_set_edges`

## Control flow
- The file starts with range predicates and overflow reasoning helpers. `check_for_binary_op_overflow` combines operand ranges, known SSA relations, and widest-int boundary checks to prove “always overflow” or “never overflow”.
- Loop handling goes through `get_scev_info` and `range_of_var_in_loop`: extract scalar evolution, reject wrapping/unknown recurrences, query ranges for init/step, compute max iteration effects, then derive a monotone loop interval.
- Condition folding has two layers:
  - Modern path: `query->range_of_stmt` returns a singleton boolean range, so `fold_cond` rewrites the `gcond` directly and marks the untaken edge unexecutable.
  - Legacy path: `legacy_fold_cond_overflow` and `legacy_fold_cond` handle overflow-comparison patterns and older per-operand reasoning.
- Comparison simplification tries to collapse relational comparisons to `EQ_EXPR` or `NE_EXPR` when only one satisfying value remains, then tries to bypass redundant casted compares.
- Assignment simplification dispatches by RHS code:
  - division/modulo by power-of-two becomes shift/bit-and when sign/range guarantees make it exact;
  - `ABS_EXPR` becomes identity or negate;
  - bitwise and/or can disappear when masks are already implied by operand ranges;
  - conversion chains are shortened when intermediate conversions are observationally redundant;
  - integer-to-float conversions may insert a smaller/signed pre-conversion to use available optabs;
  - min/max choose one operand when ranges are ordered;
  - signed right shifts on values known to be only `0` or `-1` collapse to the input.
- Switch simplification intersects each case range with the switch operand range, drops unreachable labels, records dead edges, and defers CFG repairs to `cleanup_edges_and_switches`.
- Internal overflow-check builtins are rewritten into ordinary arithmetic plus explicit overflow result construction when range analysis proves the check result.
- The destructor calls `cleanup_edges_and_switches`, so users are expected to let the helper flush deferred CFG mutations at pass end.

## Dependencies
- Heavy middle-end dependencies: `tree.h`, `gimple.h`, `ssa.h`, `gimple-fold.h`, `tree-cfg.h`, `tree-ssa-loop*.h`, `cfgloop.h`, `tree-scalar-evolution.h`, `range.h`, `range-op.h`, `gimple-range.h`.
- Uses wide-int and range classes throughout for precise bound arithmetic.
- Depends on CFG hooks like `remove_edge`, dominance invalidation, and loop-fixup state.
- Uses diagnostics/dumps via `dump_file`, `dump_flags`, `print_gimple_stmt`, and `gcc_assert`.

## Integration points
- Declared interface is shared with [sources/gcc/gcc/vr-values.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/vr-values.h).
- Intended to be embedded in optimization passes that already own a `range_query`.
- Mutates GIMPLE with `gsi_insert_before`, `gsi_replace`, `gimple_assign_set_rhs_*`, `gimple_cond_make_true/false`, and `fold_stmt`.
- Touches CFG semantics by marking edges unexecutable and removing dead switch edges; callers need subsequent CFG cleanup.
- Works with internal functions such as `IFN_ADD_OVERFLOW`, `IFN_SUB_OVERFLOW`, `IFN_MUL_OVERFLOW`, and UBSan overflow checks.

## Risks
- Correctness depends on range precision. Conservative range failures mostly lose optimization, but unsound range facts would miscompile control flow or overflow behavior.
- `cleanup_edges_and_switches` is deferred; misuse of object lifetime or pass structure could leave CFG mutations pending longer than expected.
- Several transforms depend on signedness subtleties, conversion injectivity, and overflow semantics; these are classic miscompile hotspots.
- `legacy_fold_cond` is still retained with a `FIXME` comment noting it should ideally become redundant.
- Loop reasoning intentionally bails on wrapping or uncertain scalar evolution; future changes in SCEV contracts could affect simplification coverage.

## Test/build signals
- No selftests live in this file.
- Strong internal checking exists through `gcc_assert`, `gcc_checking_assert`, and dump traces.
- Pass consumers must tolerate `free_dominance_info(CDI_DOMINATORS)` and `loops_state_set(LOOPS_NEED_FIXUP)` after switch pruning.
- The file includes a large cross-section of middle-end headers, which is a signal that build breakage here often reflects API churn in GCC range, loop, or GIMPLE infrastructure.
