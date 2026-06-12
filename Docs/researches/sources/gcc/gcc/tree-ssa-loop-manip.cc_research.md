# Research: sources/gcc/gcc/tree-ssa-loop-manip.cc

## Purpose

This implementation provides high-level Tree SSA loop surgery. Its main jobs are to preserve loop-closed SSA across loop edits, construct new induction variables, duplicate/unroll loop bodies while repairing PHIs and profiles, and canonicalize a loop so all IVs derive from one explicit counter.

## Important APIs/data structures

- `loop_renamer_obstack`: temporary bitmap arena used during loop-closed SSA rewriting.
- `insert_iv_increment`: inserts increment statements before or after a computed position while fixing source locations.
- `create_iv`: emits loop preheader setup, loop header PHI, and increment statement for a new IV. Handles signed/unsigned constant steps and pointer IVs.
- Loop-closed SSA pipeline:
  - `find_uses_to_rename_*`
  - `compute_live_loop_exits`
  - `add_exit_phi`, `add_exit_phis_var`, `add_exit_phis`
  - `rewrite_into_loop_closed_ssa_1`
  - `verify_loop_closed_ssa`
- Exit/placement helpers:
  - `split_loop_exit_edge`
  - `ip_end_pos`, `ip_normal_pos`, `standard_iv_increment_position`
- Duplication/unrolling helpers:
  - `copy_phi_node_args`
  - `gimple_duplicate_loop_body_to_header_edge`
  - `can_unroll_loop_p`
  - `determine_exit_conditions`
  - `tree_transform_and_unroll_loop`
  - `tree_unroll_loop`
- Canonical IV rewrite:
  - `rewrite_phi_with_iv`
  - `rewrite_all_phi_nodes_with_iv`
  - `canonicalize_loop_ivs`

Important external structures include `class loop`, `gphi`, `gcond`, `gimple_stmt_iterator`, `edge`, `basic_block`, `bitmap`, `auto_vec`, and `class tree_niter_desc`.

## Control flow

The LCSSA repair path begins in `rewrite_into_loop_closed_ssa`. `rewrite_into_loop_closed_ssa_1` first updates or verifies ordinary SSA, scans statements and PHI inputs for uses that escape the defining loop, records per-name use blocks, optionally records loop exits, then inserts exit PHIs only where the escaping name is live. After PHI creation it calls `update_ssa` again, using the cheaper no-new-PHI mode when possible. `verify_loop_closed_ssa` later walks loop blocks and checks each SSA def is only used inside the defining loop.

The IV creation path is simpler. `standard_iv_increment_position` chooses either the latch end or the block immediately before the exit test. `create_iv` emits invariant setup on the preheader edge, creates a loop-header PHI, and inserts the increment assignment at the chosen point. Pointer IVs are normalized into `POINTER_PLUS_EXPR`, and signed constant steps may be flipped between plus and minus for readability.

The unrolling path starts with `can_unroll_loop_p`, which requires a single dominating exit, a usable exact iteration description from `number_of_iterations_exit`, no abnormal SSA names in the control expressions, duplicability, and an instruction-count budget. `tree_transform_and_unroll_loop` then derives a precondition for entering the main unrolled loop and, when needed, versions the loop to create an epilog loop. It rewrites PHIs feeding the versioned copy, duplicates the body `factor - 1` times with exit suppression in all but the last copy, repairs SSA, creates a new IV for the unrolled-loop exit test if required, rescales profile and iteration bounds, and finishes with flow, loop-structure, and LCSSA checking.

The canonicalization path uses `canonicalize_loop_ivs` to choose a wide enough integer type, convert the iteration bound if necessary, create a `{0, +1}` counter IV, rewrite eligible loop-header PHIs as expressions of that counter, and then replace the loop exit test with `counter < nit`.

## Dependencies

This file is tightly coupled to GCC middle-end infrastructure:

- Tree SSA creation and repair: `make_ssa_name`, `create_phi_node`, `update_ssa`, `verify_ssa`.
- CFG/loop utilities: `split_edge`, `duplicate_loop_body_to_header_edge`, `loop_version`, loop exit recording, dominance queries, profile scaling.
- Scalar evolution and IV analysis: `simple_iv`, `number_of_iterations_exit`, `scev_reset`.
- GIMPLE building and folding: `gimple_build_assign`, `gimple_build_cond`, `force_gimple_operand`, `fold_build*`.
- Debug/checking hooks: `checking_verify_flow_info`, `checking_verify_loop_structure`, `dump_file`, `flag_checking`.

`tree-ssa-loop-niter.h` is a direct dependency for the unrolling legality and exit-condition derivation path.

## Integration points

- Loop optimizers call `rewrite_into_loop_closed_ssa` after peeling, versioning, distribution, or other structural loop edits.
- Unrolling/vectorization-style transforms can supply a `transform_callback` to mutate the main loop before duplication.
- `split_loop_exit_edge` is an integration point for any pass that needs an extra block on an exit while keeping LCSSA intact.
- `canonicalize_loop_ivs` feeds passes that want a single normalized trip counter before further simplification.
- The file bridges low-level CFG transformations with Tree SSA invariants, so it sits between generic loop CFG utilities and higher-level optimization passes.

## Risks

- LCSSA live-exit computation intentionally uses loop nesting plus dominance as a fast approximation; mistakes here would create missing or redundant exit PHIs and silently corrupt later SSA reasoning.
- Unrolling depends on exact control-IV facts from niter analysis. Assumptions about overflow, abnormal SSA names, or exit uniqueness are correctness boundaries.
- `tree_transform_and_unroll_loop` mutates CFG, SSA, edge probabilities, and loop iteration metadata in one routine; stale references or partial updates would be hard to debug.
- `canonicalize_loop_ivs` rewrites loop-header PHIs only when `simple_iv` succeeds, so mixed canonical and non-canonical IVs can remain if analysis is incomplete.
- Several paths are optimized for checking builds or dump-time diagnostics, which means release behavior may not expose invariant breaks until later passes fail.

## Test/build signals

- The file contains explicit checking hooks: `verify_loop_closed_ssa`, `checking_verify_flow_info`, `checking_verify_loop_structure`, and `checking_verify_loop_closed_ssa`.
- Detailed dump output exists for created LCSSA PHIs and some verification paths via `dump_file` and `TDF_DETAILS`, indicating expected use in compiler debugging sessions.
- `can_unroll_loop_p` enforces `param_max_unrolled_insns`, so build/runtime tunables directly gate behavior.
- The need to call `update_ssa` in multiple phases is a strong signal that any regression here would surface as SSA verifier failures, not just missed optimizations.
