# Research: sources/gcc/gcc/tree-predcom.cc

## Purpose

`tree-predcom.cc` implements GCC's predictive commoning loop optimization pass (`pcom`). The pass looks for loop-carried reuse opportunities among memory references, especially loads and stores that touch the same locations across successive iterations, then rewrites the loop to carry values in SSA temporaries instead of repeatedly reloading or redundantly storing memory. The file also handles optional loop unrolling when unrolling is needed to realize the cross-iteration value rotation efficiently.

## Important APIs/Data Structures

- `class dref_d` / `typedef ... *dref`
  - Per-reference analysis record for a loop data reference or loop-carried phi surrogate.
  - Tracks the originating `data_reference *`, owning `gimple *stmt`, `name_defined_by_phi`, dominance position, compile-time offset, computed reuse distance, and `always_accessed`.
- `enum chain_type`
  - Classifies reuse chains as `CT_INVARIANT`, `CT_LOAD`, `CT_STORE_LOAD`, `CT_STORE_STORE`, or `CT_COMBINATION`.
- `struct chain`
  - Central transformation unit.
  - Holds participating `dref`s, maximum reuse distance (`length`), temporary SSA variables (`vars`), initializer/finalizer trees, generated `gimple_seq`s, and flags describing access safety and combination state.
- `enum ref_step_type`
  - Captures whether a component's reference step is known zero, known nonzero, or unresolved.
- `struct component`
  - Connected component of the loop data-dependence graph. Used as the intermediate grouping between raw references and transformable chains.
- `class pcom_worker`
  - Encapsulates all per-loop state: `m_loop`, collected data references, dependence relations, discovered chains, looparound-phi bookkeeping, and affine expansion cache.
  - Main methods:
    - `tree_predictive_commoning_loop`
    - `execute_pred_commoning`
    - `split_data_refs_to_components`
    - `filter_suitable_components`
    - `determine_roots`
    - `prepare_initializers`
    - `prepare_finalizers`
    - `try_combine_chains`
- Pass entry points:
  - `tree_predictive_commoning`
  - `run_tree_predictive_commoning`
  - `pass_predcom`
  - `make_pass_predcom`
- Key helpers shaping legality and transformation:
  - `determine_offset`
  - `suitable_component_p`
  - `valid_initializer_p`
  - `find_looparound_phi`
  - `add_looparound_copies`
  - `determine_unroll_factor`
  - `replace_phis_by_defined_names`
  - `execute_pred_commoning_cbck`

## Control Flow

- The file header describes the intended algorithm in six major stages: group references by dependence, filter to structurally similar groups, choose reuse roots and distances, combine compatible chains, synthesize SSA temporaries/phis/initializers, and optionally unroll to remove latch-copy overhead.
- `tree_predictive_commoning(bool allow_unroll_p)` is the pass-wide driver.
  - Initializes original-copy tables.
  - Iterates innermost loops with `loops_list(cfun, LI_ONLY_INNERMOST)`.
  - Runs only on loops selected by `optimize_loop_for_speed_p`.
  - Aggregates whether loops changed, whether any unrolling happened, and whether loop-closed SSA must be repaired.
- `pcom_worker::tree_predictive_commoning_loop` performs the per-loop pipeline.
  - Rejects trivially single-iteration loops.
  - Calls `compute_data_dependences_for_loop` to populate `m_datarefs` and `m_dependences`.
  - Converts dependence relations into `component`s with `split_data_refs_to_components`.
  - Filters them through `filter_suitable_components`, which relies on `suitable_component_p` to enforce same-base/same-step/small-constant-distance style constraints.
  - Calls `determine_roots` to turn components into reuse chains and compute distances from chain roots.
  - Calls `prepare_initializers` and `prepare_finalizers` to materialize preheader loads and post-loop stores required by the transformation.
  - Calls `try_combine_chains` to merge chains that are always consumed together under the same operator, reducing the number of carried temporaries.
  - Decides whether to unroll based on `determine_unroll_factor` and `can_unroll_loop_p`.
  - Either:
    - rewrites the loop directly with `execute_pred_commoning`, or
    - routes through `tree_transform_and_unroll_loop` with `execute_pred_commoning_cbck` after replacing direct phi pointers with SSA-name placeholders to survive CFG/phi reallocation.
- `execute_pred_commoning` and `execute_pred_commoning_chain` perform the IR rewriting.
  - They replace eligible loads with carried SSA values, build or reuse looparound phis, remove now-dead statements, and track temporary variables for later cleanup.
- After all loops finish, `tree_predictive_commoning` schedules GCC cleanup work:
  - `TODO_update_ssa_only_virtuals` always when something changed.
  - `scev_reset`, `rewrite_into_loop_closed_ssa`, and `TODO_cleanup_cfg` when unrolling or loop-closed SSA damage requires broader repair.
- `pass_predcom::gate` enables the pass either explicitly via `flag_predictive_commoning` or implicitly from loop vectorization when predictive commoning was not explicitly configured; implicit mode disables unrolling.
- `pass_predcom::execute` computes `allow_unroll_p` from the user-facing flag and calls `run_tree_predictive_commoning`.

## Dependencies

- Core GCC middle-end infrastructure:
  - `tree.h`, `gimple.h`, `ssa.h`, `tree-ssa.h`, `tree-pass.h`, `gimple-iterator.h`
- Loop and scalar-evolution analysis:
  - `cfgloop.h`, `tree-ssa-loop.h`, `tree-ssa-loop-niter.h`, `tree-scalar-evolution.h`, `tree-affine.h`
- Data-reference and dependence analysis:
  - `tree-data-ref.h`
- SSA and CFG rewriting support:
  - `tree-into-ssa.h`, `tree-ssa-loop-manip.h`, `gimplify-me.h`
- Alias and memory reasoning:
  - `alias.h`, `tree-ssa-address.h`
- Miscellaneous integration:
  - `opts.h`, `predict.h`, `builtins.h`, `dump_file`/`dump_flags`

## Integration Points

- Consumes loop data-reference and dependence information produced by GCC's dependence-analysis infrastructure rather than discovering memory patterns itself.
- Rewrites GIMPLE/SSA form and depends on downstream SSA repair, scalar cleanup, CFG cleanup, and SCEV invalidation when loops are materially changed.
- Integrates with loop unrolling machinery through `tree_transform_and_unroll_loop`.
- Respects optimization policy:
  - loop profitability via `optimize_loop_for_speed_p`
  - pass gating via `flag_predictive_commoning`
  - implicit enablement via `flag_tree_loop_vectorize`
- Uses `dump_file` detail output to integrate with GCC's pass-dump/debug workflow.

## Risks

- Correctness depends on compile-time-provable distances and structurally aligned references. If `determine_offset` or reference-step classification is wrong, the pass can substitute values across the wrong iteration.
- The transformation is intentionally conservative around trapping initializers and ambiguous accesses. That protects correctness, but also means precision loss or missed opportunities are common.
- Store-store handling is explicitly restricted; the file notes unsupported multi-exit-loop cases and deliberately suppresses unrolling when store-store chains are involved.
- The pass has delicate phi/SSA lifetime issues. The `replace_phis_by_defined_names` workaround shows that loop transforms can invalidate stored `gphi *` pointers mid-pass.
- `MAX_DISTANCE` depends on `target_avail_regs`, so transformation aggressiveness is partly register-pressure heuristic and target-sensitive.
- Chain combination and reassociation can reduce carried state, but it also increases dependence on operator legality and exact expression matching.

## Test/Build Signals

- Rich dump support is present throughout:
  - loop-level progress messages
  - component dumps
  - chain dumps
  - explicit reasons for failed analysis or skipped transformation under `TDF_DETAILS`
- The file uses `gcc_assert` and `gcc_checking_assert` in legality-sensitive helpers such as chain ordering and reference suitability.
- Pass registration is explicit via `pass_data_predcom` and `make_pass_predcom`, so successful build integration requires this file to compile cleanly into the GIMPLE pass pipeline.
- Return flags from `tree_predictive_commoning` drive GCC's TODO machinery, which is a strong signal that this pass expects follow-up SSA/CFG rebuild steps rather than being self-contained.
