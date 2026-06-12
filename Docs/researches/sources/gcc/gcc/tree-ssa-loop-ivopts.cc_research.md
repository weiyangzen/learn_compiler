# Research: sources/gcc/gcc/tree-ssa-loop-ivopts.cc

## Purpose

This file implements GCC's GIMPLE SSA induction-variable optimization pass. Its job is to analyze one loop at a time, identify induction-variable uses worth optimizing, synthesize candidate IV representations, cost those candidates using target-aware heuristics, select a low-cost set under register-pressure and complexity constraints, rewrite the loop to use the chosen IVs, and remove dead IV definitions afterward. The pass covers classic strength reduction, IV coalescing, IV elimination, address-mode formation, compare rewriting, and target-specific support for low-overhead/doloop-style loops.

## Important APIs/data structures

### Exported / externally visible routines

- `tree_ssa_iv_optimize`
  - Top-level pass entry point.
- `contains_abnormal_ssa_name_p`
  - Expression walker used to reject unsafe SSA names, especially in trip-count reasoning.
- `outermost_invariant_loop_for_expr`
  - Returns the outermost loop relative to which an expression is syntactically invariant.
- `expr_invariant_in_loop_p`
  - Boolean invariance test used during rewrite and candidate reasoning.
- `may_be_nonaddressable_p`
  - Rejects trees that cannot safely serve as addressable memory objects.
- Dump helpers:
  - `dump_iv`, `dump_use`, `dump_groups`, `dump_cand`

### Core state model

- `struct iv`
  - Canonical description of an induction variable:
  - `base`, `step`, `ssa_name`
  - `base_object` for address-oriented reasoning
  - `nonlin_use`, `biv_p`, `no_overflow`, `have_address_use`
- `struct version_info`
  - Per-SSA-version cache containing discovered `iv`, invariant IDs, nonlinear-use marker, and "preserve original biv" state.
- `enum use_type`
  - Classifies interesting uses as nonlinear expressions, explicit reference addresses, pointer-argument addresses, or compare uses.
- `class comp_cost`
  - Arithmetic cost object with runtime cost, code complexity estimate, and scratch storage; supports comparison and accumulation operators.
- `class cost_pair`
  - Cost of expressing one use-group with one candidate, plus auxiliary data for invariant dependencies and compare elimination (`comp`, `value`).
- `struct iv_use`
  - One interesting occurrence of an IV in a statement; stores group membership, IR location, memory type, and stripped address-base/offset data.
- `struct iv_group`
  - Groups related uses so they share candidate costing and a selected candidate.
- `enum iv_position`
  - Candidate placement policy:
  - `IP_NORMAL`, `IP_END`, `IP_BEFORE_USE`, `IP_AFTER_USE`, `IP_ORIGINAL`
- `struct iv_cand`
  - One candidate IV representation, including placement, increment site, pre/post vars, candidate cost, invariant dependencies, original-IV provenance, and doloop marker.
- `struct ivopts_data`
  - Per-loop/per-pass working set:
  - current loop, cached iteration descriptions, SSA-version table, invariant-expression table, groups, candidates, base-object cache, common-candidate table, optimization-mode flags, and doloop metadata.
- `class iv_ca`
  - A complete assignment of candidates to groups, tracking used candidates, invariant usage, and total cost.
- `struct iv_ca_delta`
  - Rollback-friendly diff used while searching the candidate assignment space.

### Supporting caches / hash tables

- `iv_common_cand`
  - Aggregates identical `{base, step}` pairs derived from multiple uses so shared candidates can be introduced.
- `iv_inv_expr_ent`
  - Interns loop-invariant expressions for reuse and cost accounting.

## Control flow

### Top-level pass pipeline

`tree_ssa_iv_optimize` performs:

1. `tree_ssa_iv_optimize_init`
   - Allocates pass-global work structures for the current function.
2. `mark_ssa_maybe_undefs`
   - Annotates potentially undefined SSA names before candidate formation.
3. Loop walk `loops_list (cfun, LI_FROM_INNERMOST)`
   - Processes loops from inner to outer, which matches the pass comment and helps keep nested-loop interactions manageable.
4. Per loop, `tree_ssa_iv_optimize_loop`
5. `release_defs_bitset`
   - Deletes eliminated IV defs accumulated in `toremove`.
6. `scev_reset_htab` and `free_numbers_of_iterations_estimates`
   - Invalidates scalar-evolution and iteration caches because IV structure changed.
7. `tree_ssa_iv_optimize_finalize`
   - Frees all remaining storage.

### Per-loop pipeline

`tree_ssa_iv_optimize_loop` is the pass spine:

1. Cache loop metadata:
   - current loop, location, optimize-for-speed flag, single-exit info, body blocks.
2. `find_induction_variables`
   - Finds basic and derived IVs in the loop body, recording them in `version_info`.
3. `find_interesting_uses`
   - Scans PHIs, statements, and loop exits to record nonlinear, address, and compare uses.
   - Splits address groups afterward via `split_address_groups`.
4. Abort if group count exceeds `MAX_CONSIDERED_GROUPS`.
5. `determine_scaling_factor`
   - Uses profile frequencies to scale cost importance per basic block.
6. `analyze_and_mark_doloop_use`
   - Predicts low-overhead loop opportunity and marks eligible compare groups.
7. `find_iv_candidates`
   - Synthesizes standard, doloop, biv-based, use-derived, stripped-base, scaled-step, and autoincrement candidates.
8. `determine_iv_costs`
   - Costs each candidate itself.
9. `determine_group_iv_costs`
   - Costs expressing each use group with each relevant candidate.
10. `determine_set_costs`
    - Adds register-pressure / set-size costs.
11. `find_optimal_iv_set`
    - Searches for the best candidate assignment, trying both an original-IV-biased and non-original-biased strategy.
12. `create_new_ivs`
    - Materializes selected candidates in GIMPLE.
13. `rewrite_groups`
    - Rewrites every interesting use to the selected IV form.
14. `remove_unused_ivs`
    - Marks dead original IV defs for later release.
15. `free_loop_data`
    - Clears per-loop allocations and caches.

### Use discovery flow

- `find_interesting_uses` iterates loop blocks and outgoing edges.
- `find_interesting_uses_stmt` dispatches by statement kind:
  - compares go through `find_interesting_uses_cond`
  - address-like expressions go through `find_interesting_uses_address`
  - generic operands go through `find_interesting_uses_op`
- `record_group_use` either appends to an existing compatible group or allocates a new `iv_group`.
- Address uses are normalized with stripped constant offsets and base-address decomposition, enabling group formation and more accurate address-mode costing.

### Candidate discovery flow

- `add_standard_iv_candidates`
  - Adds zero-based unit-step integer IVs in one or more machine-feasible widths.
- `add_iv_candidate_for_bivs`
  - Reuses original basic IVs, plus zero-based variants, and preserves the exact original PHI/update form through `IP_ORIGINAL` when legal.
- `add_iv_candidate_for_groups`
  - Adds candidates from representative uses in each group.
- `record_common_cand` / `add_iv_candidate_derived_from_uses`
  - Promotes identical candidate shapes shared by multiple uses.
- `add_autoinc_candidates`
  - Introduces pre/post increment candidates only when the use placement dominates correctly, the step is constant, and target addressing modes support the form.
- `add_iv_candidate_for_doloop`
  - Adds a countdown candidate tailored for later RTL low-overhead-loop formation.

### Costing and selection flow

- Group/candidate cost maps are allocated by `alloc_use_cost_map`.
- `determine_group_iv_cost` dispatches to:
  - `determine_group_iv_cost_generic`
  - `determine_group_iv_cost_address`
  - `determine_group_iv_cost_cond`
- Costing uses:
  - expression-affine reconstruction (`get_computation_aff*`)
  - address cost estimation (`get_address_cost`)
  - direct computation / elimination checks for compares (`may_eliminate_iv`, `iv_elimination_compare_*`)
  - profile-weight scaling and invariant preservation costs
- `find_optimal_iv_set` compares two search strategies and installs the selected candidate into each `iv_group`.

### Rewrite flow

- `create_new_iv`
  - Places the increment before exit test, at latch end, before/after a use, or preserves the original IV.
  - Hoists step computations to the preheader and rewrites undefined-overflow-prone code into defined form when necessary.
- `rewrite_groups`
  - Dispatches to:
  - `rewrite_use_nonlinear_expr`
  - `rewrite_use_address`
  - `rewrite_use_compare`
- `rewrite_use_address`
  - Uses `create_mem_ref` and alias-type selection to build legal memory references, with special handling for pointer-argument uses and awkward `TARGET_MEM_REF` fallback cases.
- `rewrite_use_compare`
  - Prefers IV elimination and direct bound substitution when available; otherwise synthesizes the compare operand from the selected candidate.
- `adjust_iv_update_pos`
  - Performs a local peephole reorder of IV update vs. memory reference to help later instruction combining without extending live ranges unnecessarily.

## Dependencies

This file is deeply integrated with GCC middle-end and target infrastructure. Major dependency clusters visible in the include list and call sites:

- GIMPLE / SSA / CFG / loop framework
  - `gimple.h`, `ssa.h`, `tree-cfg.h`, `cfgloop.h`, `tree-ssa.h`, `tree-ssa-loop.h`, `tree-ssa-loop-manip.h`
- Scalar evolution and iteration analysis
  - `tree-scalar-evolution.h`, `tree-ssa-loop-niter.h`
- Affine/address reasoning
  - `tree-affine.h`, `tree-ssa-address.h`
- Alias/reference information
  - `alias.h`
- Target hooks and RTL-backed cost modeling
  - `backend.h`, `rtl.h`, `emit-rtl.h`, `recog.h`, `expmed.h`, `insn-config.h`, `tm_p.h`
- IR building / folding / gimplification
  - `fold-const.h`, `gimple-fold.h`, `gimplify.h`, `gimplify-me.h`
- Vector/internal function interactions
  - `builtins.h`, `tree-vectorizer.h`
- Debug / dump / diagnostics
  - `gimple-pretty-print.h`, `dbgcnt.h`

The file also relies on many target-specific hooks and predicates, especially for address-mode cost estimation and doloop prediction. The top-file FIXME explicitly notes that some costs are still computed by expanding expressions to RTL in this pass, which is an architectural dependency boundary GCC considers imperfect.

## Integration points

- GCC loop optimization pipeline
  - `tree_ssa_iv_optimize` is the pass entry used after loops and SSA form are established.
- Scalar-evolution consumers
  - The pass invalidates SCEV and iteration caches after rewriting, so later passes must rebuild or query fresh state.
- Target backends
  - Addressing-mode profitability, autoincrement support, and doloop handling depend on target hooks and machine descriptions.
- Later GIMPLE and RTL optimizations
  - The pass intentionally creates forms that later CSE, MEM_REF lowering, instruction combining, and RTL doloop conversion can exploit.
- Debug info maintenance
  - The file updates debug uses when original defs are removed or replaced, which ties it into GCC's debug-bind maintenance path.
- Dump infrastructure
  - Rich `dump_file` logging exists throughout the pipeline for loop-by-loop diagnosis.

## Risks

- Cost-model complexity risk
  - The pass mixes abstract affine reasoning with target-specific RTL-oriented cost estimation. Wrong heuristics can easily regress performance even when the transformed IR is correct.
- Undefined-overflow / type-conversion risk
  - The implementation works hard to move non-original candidates into unsigned-compatible types and rewrites hoisted step computations into defined form. Missing one of these cases would create latent miscompilations.
- Address legality risk
  - Address use rewriting relies on subtle addressability, alias-type, base-object, and storage-order checks. `may_be_nonaddressable_p` and `create_mem_ref` fallback handling show this is a fragile area.
- Abnormal-PHI safety risk
  - Trip-count reasoning is explicitly rejected when abnormal SSA names appear; if a future change bypassed `contains_abnormal_ssa_name_p`, the pass could build overlapping or invalid live ranges.
- Search-space explosion risk
  - The file contains hard bounds like `MAX_CONSIDERED_GROUPS` and candidate-pruning policies, indicating the optimization can become too expensive on large loops.
- Doloop coupling risk
  - The low-overhead-loop path is target-sensitive and depends on later RTL transformations actually firing; inaccurate prediction could bias candidate choice without payoff.
- Maintenance risk from hidden invariants
  - Many routines depend on loop form, dominance, latch emptiness, statement ordering, and exact GIMPLE shapes (`GIMPLE_PHI`, `GIMPLE_COND`, specific internal fns). These assumptions are scattered and easy to break with adjacent refactors.

## Test/build signals

- Build signals
  - The file is large, template-heavy, and include-dense; most API drift in loop/SSA/target interfaces would fail at compile time.
- Dump-based validation signals
  - Extensive `TDF_DETAILS` output exists for loops, groups, candidates, costs, and selected IV sets. That is a strong signal the pass is intended to be debugged through compiler dumps.
- Runtime/functional signals
  - Correctness-sensitive checkpoints include:
  - successful iteration-count discovery
  - safe handling of abnormal PHIs
  - legality of rewritten addresses
  - preservation of debug statements when original IV defs are removed
- Performance signals
  - The pass uses profile-informed scaling, register-pressure estimates, and target address costs, so benchmark regressions are a primary signal for defects even when generated code remains correct.
- Structural cleanup signals
  - `scev_reset_htab`, `free_numbers_of_iterations_estimates`, `release_defs_bitset`, and `free_loop_data` show the pass expects downstream analyses to observe rewritten loop state and not stale caches.
