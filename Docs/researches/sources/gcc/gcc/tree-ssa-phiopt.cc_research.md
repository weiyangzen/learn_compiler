# Research: sources/gcc/gcc/tree-ssa-phiopt.cc

## Purpose

`tree-ssa-phiopt.cc` is GCC's main SSA PHI optimization file. It recognizes control-flow patterns around conditional branches and PHIs, then rewrites them into simpler straight-line SSA forms. The file covers more than one optimization family: PHI simplification (`phiopt`), conditional-store elimination/sinking (`cselim`), load hoisting in diamonds, and several specialized pattern rewrites such as min/max selection, value propagation through equality tests, builtin-at-zero elimination, and `<=>` comparison lowering.

## Important APIs and Data Structures

- `single_non_singleton_phi_for_edges(...)`: finds the one nontrivial PHI in a merge block for two candidate edges, rejecting virtual PHIs or multiple distinct value PHIs. Many transforms use this as a structural precondition.
- `replace_phi_edge_with_variable(...)`: central CFG rewrite helper. It updates a PHI argument, removes or simplifies the controlling conditional, adjusts edge flags/probabilities, handles empty forwarding blocks, invalidates loop iteration estimates on loop exits, optionally runs local DCE, and emits dump/statistics output.
- Factoring and simplification helpers:
  - `is_factor_profitable(...)` and `factor_out_conditional_operation(...)` decide whether matching operations on both sides of a branch should be pulled out of the PHI.
  - `phiopt_early_allow(...)` and `gimple_simplify_phiopt(...)` constrain and perform `COND_EXPR` simplification, with a stricter subset for early phiopt.
  - `match_simplify_replacement(...)` ties the pattern matcher to CFG/PHI rewriting and can move one cheap feeder statement from predecessor blocks before replacing the PHI.
- Value-pattern helpers:
  - `value_replacement(...)` folds equality/inequality-driven PHIs into direct values and also handles some arithmetic neutral/absorbing-element cases.
  - `jump_function_from_stmt(...)` symbolically peels simple address computations used by `value_replacement`.
  - `spaceship_replacement(...)` recognizes PHI encodings of C++20 three-way comparison results and rewrites later comparisons directly in terms of the original operands.
  - `cond_removal_in_builtin_zero_pattern(...)` removes guards around builtins such as `popcount`, `clz`, `ctz`, and related zero-defined cases when the PHI already encodes the zero result.
- Store motion and memory-safety helpers:
  - `cond_store_replacement(...)`, `cond_if_else_store_replacement_1(...)`, `cond_if_else_store_replacement_limited(...)`, and `cond_if_else_store_replacement(...)` sink conditional stores or merge paired stores into join blocks.
  - `ref_to_bb`, `refs_hasher`, `nontrapping_dom_walker`, and `get_non_trapping()` compute a set of memory references that are safe to treat as non-trapping for store sinking.
  - `local_mem_dependence(...)` and `trailing_store_in_bb(...)` provide local dependence checks for hoisting/sinking cases.
- Load-motion helpers:
  - `hoist_adjacent_loads(...)` speculatively hoists structurally adjacent field loads from diamond branches into the branch head when target and cache-line constraints make conditional-move lowering plausible.
  - `gate_hoist_loads()` ties that transform to target support and `-fhoist-adjacent-loads`.
- Pass wrappers:
  - `pass_phiopt`, controlled by `flag_ssa_phiopt`, with an `early_p` mode parameter.
  - `pass_cselim`, controlled by `flag_tree_cselim`, for store sinking/elimination.

## Control Flow

Both passes share the pattern walker `execute_over_cond_phis(...)`. It traverses basic blocks in `single_pred_before_succ_order()` so inner conditionals are simplified before their predecessors, detects either a simple conditional-forwarding pattern or a diamond, rejects abnormal edges, and hands the structural tuple `(cond_bb, bb1, bb2, e1, e2, diamond_p, cond_stmt)` to a callback.

`pass_phiopt::execute`:

- Computes dominators and marks maybe-undef SSA names.
- Optionally enables `hoist_adjacent_loads` when not in early mode and target hooks say conditional-move-based hoisting is worthwhile.
- For diamonds, may first hoist adjacent loads and repeatedly try limited if/else store sinking to expose cleaner PHIs.
- Locates the merge block and its PHIs. If predecessor shapes are simple enough, it first tries `factor_out_conditional_operation` on each PHI and restarts scanning when it succeeds.
- On non-diamond patterns outside early mode, it tries `value_replacement` before demanding a single interesting PHI, because that transform can reason across multiple PHIs.
- For a single nontrivial PHI, it tries in order:
  - `match_simplify_replacement`
  - `cond_removal_in_builtin_zero_pattern` in non-early, non-diamond cases
  - `spaceship_replacement` on suitable compare-result PHIs
- Returns `TODO_cleanup_cfg` if any rewrite changed control flow.

`pass_cselim::execute`:

- Initializes loop/SCEV support because the dependence utilities require it.
- Computes dominators and collects the set of non-trapping memory references through `get_non_trapping()`.
- Reuses `execute_over_cond_phis(...)` to look for either diamonds with stores on both arms or single-middle-block conditional stores.
- Runs `cond_if_else_store_replacement(...)` for diamond cases and `cond_store_replacement(...)` for the single-store pattern.
- Commits edge inserts and requests `TODO_cleanup_cfg | TODO_update_ssa_only_virtuals` when it moved memory operations.

## Dependencies

- Core SSA/GIMPLE APIs: PHI creation and mutation, SSA use/def walking, statement iterators, DCE helpers, debug bind support, `reset_flow_sensitive_info`, and range metadata helpers.
- CFG and loop analysis: dominance/post-dominance queries, edge redirection, block deletion, loop exit invalidation, and loop/SCEV initialization for store dependence analysis.
- Match-and-simplify engine: `gimple_match_op`, `maybe_push_res_to_seq`, `annotate_all_with_location`, and folding utilities.
- Alias and data-reference analysis: `find_data_references_in_bb`, `compute_all_dependences`, `stmt_may_clobber_ref_p_1`, memory reference equality via `operand_equal_p`, and target/machine hooks for movcc and cache-line behavior.
- Target and option state: flags such as `flag_ssa_phiopt`, `flag_tree_cselim`, `flag_hoist_adjacent_loads`, `flag_tree_loop_if_convert`, vectorization flags, and parameters like `param_phiopt_factor_max_stmts_live`, `param_l1_cache_line_size`, and `param_max_stores_to_sink`.

## Integration Points

- `tree-ssa-phiprop.cc` prepares patterns that this file can recognize by turning address PHIs plus dereferences into value PHIs.
- The file participates directly in GCC's pass manager through `make_pass_phiopt` and `make_pass_cselim`, and its return flags drive later CFG cleanup and virtual SSA repair.
- Several transforms preserve or repair ancillary compiler state: debug binds, SSA range info, branch probabilities, and loop iteration estimates.
- The store-sinking path is explicitly tied to downstream vectorization/if-conversion profitability, so `cselim` is not only a cleanup pass but also a canonicalization pass for later loop optimizers.

## Risks

- CFG surgery is pervasive. `replace_phi_edge_with_variable` can delete blocks, redirect edges, or freeze a branch to a constant outcome, so stale dominator or loop metadata would be dangerous without the file's explicit cleanup/invalidation steps.
- Many rewrites speculate code motion. The file guards against undefined behavior, traps, volatile accesses, nontrivial side effects, and hot/cold user predictors, but those checks are spread across individual transforms rather than centralized.
- `value_replacement` and builtin-zero folding depend on exact PHI/condition alignment; incorrect edge-to-argument mapping would silently miscompile. The code repeatedly normalizes true/false edges and PHI arguments to reduce that risk.
- Store sinking is alias-sensitive. The limited fast path depends on virtual-PHI structure, while the full path depends on data-reference and dependence analysis plus the `nontrapping_dom_walker` approximation.
- `spaceship_replacement` is structurally complex and handles partial-ordering and debug-info preservation. Its correctness depends on matching long compare chains and on careful treatment of NaN-sensitive floating comparisons.

## Test/Build Signals

- The file registers two optimization passes: `"phiopt"` and `"cselim"`.
- `pass_phiopt` requires `PROP_cfg | PROP_ssa` and requests `TODO_cleanup_cfg` on CFG-changing rewrites. `pass_cselim` additionally requests `TODO_update_ssa_only_virtuals` after moving stores/loads.
- Numerous `statistics_counter_event` sites provide internal evidence for which transform fired: factor-out, match-simplify, value replacement, spaceship replacement, conditional store replacement, if-then-else store replacement, and hoisted loads.
- The file is heavily instrumented with `dump_file`/`dump_flags` tracing, which is the primary built-in validation signal for GCC developers inspecting optimizer behavior.
