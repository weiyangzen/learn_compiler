# Research: sources/gcc/gcc/gimple-loop-interchange.cc

## Purpose
This file implements GCC’s GIMPLE loop interchange pass. It analyzes perfect or restricted-near-perfect loop nests, checks dependence legality and profitability, handles limited reduction patterns, and rewrites loop nests so a more cache-friendly or vectorization-friendly loop becomes inner or outer.

## Important APIs/data structures
- Core analysis records:
  - `induction`
  - `reduction`
  - `loop_cand`
- `loop_cand` methods cover carried-variable analysis, reduction classification, LCSSA checks, and transformability:
  - `analyze_carried_vars`
  - `analyze_lcssa_phis`
  - `can_interchange_p`
  - reduction helpers such as `classify_simple_reduction`, `analyze_iloop_reduction_var`
- Transform driver class `tree_loop_interchange` with key methods:
  - `valid_data_dependences`
  - `update_data_info`
  - `interchange_loops`
  - `interchange`
- Nest preparation/profitability helpers:
  - `proper_loop_form_for_interchange`
  - `prepare_data_references`
  - `prepare_perfect_loop_nest`
  - `compute_access_strides`
  - `should_interchange_loops`
  - `should_interchange_loop_nest`
  - `tree_loop_interchange_compute_ddrs`
- Pass class `pass_linterchange`.

## Control flow
- `pass_linterchange::execute` exits early if there are too few loops, then iterates only innermost loops.
- For each innermost loop, `prepare_perfect_loop_nest`:
  1. Walks outward to find the maximal eligible nest shape via `proper_loop_form_for_interchange`.
  2. Collects data references, shrinking the nest if some outer references are too hard to analyze.
  3. Computes access strides.
  4. Checks whether any adjacent pair looks profitable enough to consider.
  5. Builds dependence relations, possibly stripping outer loops until legality becomes decidable.
- If preparation succeeds, `tree_loop_interchange::interchange` repeatedly tries adjacent swaps from inner toward outer:
  1. `valid_data_dependences` checks legality for the candidate pair.
  2. `loop_cand` objects analyze carried vars, reductions, PHIs, and unsupported side effects.
  3. `should_interchange_loops` compares stride ratios, number of invariant references, statement costs, and sequence properties to judge profitability.
  4. `interchange_loops` rewires induction variables and associated statements.
  5. `update_data_info` refreshes dependence/reference metadata for further swaps.
- After transformations, `simple_dce_from_worklist` cleans up dead statements.

The file also contains specialized reduction handling so outer-loop load/store motion can be undone when necessary to make interchange legal.

## Dependencies
- Depends on nearly all loop-analysis subsystems: scalar evolution, loop manipulation, niter analysis, ivopts, DCE, data-reference/dependence analysis, and vectorizer stride reasoning.
- Uses iterator utilities for statement movement (`gsi_move_after`, `gsi_move_before`) and PHI traversal.
- Profitability relies on params such as `param_loop_interchange_max_num_stmts`, `param_loop_max_datarefs_for_datadeps`, and `param_loop_interchange_stride_ratio`.

## Integration points
- Registered by `make_pass_linterchange`.
- Gated by `flag_loop_interchange`.
- Runs on CFG form and, when changed, returns `TODO_update_ssa_only_virtuals` plus any work requested by `loop_invariant_motion_in_fun`, then resets scalar-evolution state with `scev_reset`.
- Strongly connected to data-reference analysis and vectorization profitability heuristics, so its output affects later memory-optimization and vector passes.

## Risks
- The legality pipeline is complex and conservative; dependence misclassification would be catastrophic, while over-conservatism loses optimization.
- Reduction support is deliberately limited; unsupported but superficially similar patterns may be mishandled or rejected.
- The transform moves statements across loop boundaries, so side-effect screening and PHI/LCSSA handling are critical correctness boundaries.
- Profitability is heuristic and architecture-sensitive, especially the stride-ratio thresholds and statement-cost model.
- The file is large and stateful, making partial reasoning difficult; changes in one helper can affect nest pruning, legality, and profitability simultaneously.

## Test/build signals
- The pass emits rich `dump_file` detail, including considered nests, reduction analysis, stride dumps, and interchange decisions.
- Correctness after changes depends on SSA, loop, and dependence invariants rather than simple compilation success.
- Useful regression signals include:
  - no transform on malformed or nonrectangular nests,
  - successful interchange on matrix-style loop nests,
  - preserved reductions/LCSSA,
  - expected `TODO_update_ssa_only_virtuals` and follow-up loop-invariant-motion behavior.
