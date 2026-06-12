# Research: sources/gcc/gcc/gimple-ssa-backprop.cc

## Purpose
`gimple-ssa-backprop.cc` implements an SSA optimization pass that propagates usage properties backwards from uses to definitions. In the current implementation the tracked property is whether the sign bit of a floating-point or complex value matters, enabling sign-changing operations such as `fabs`, unary negation, or `copysign` to be removed or bypassed when all uses are sign-insensitive.

## Important APIs/Data Structures
`usage_info` is the lattice element for the pass. Right now it contains one bit, `ignore_sign`, together with intersection operators, equality, and `intersection_identity()` for optimistic initialization.

The main worker is class `backprop`, which holds:
- `m_info_map`: sparse mapping from SSA name to useful `usage_info`.
- `m_vars`: postorder list of SSA names with associated usage info.
- `m_visited_blocks` and `m_visited_phis`: state for optimistic first-pass handling of backedge PHIs.
- `m_worklist` and `m_worklist_names`: fixed-point iteration queue.
- `m_info_pool`: allocator for `usage_info`.

The important behavior is split across:
- Use classification: `process_builtin_call_use`, `process_assign_use`, `process_phi_use`, `process_use`.
- Dataflow: `intersect_uses`, `process_var`, `reprocess_inputs`, `process_block`.
- Rewriting: `strip_sign_op_1`, `strip_sign_op`, `prepare_change`, `complete_change`, `optimize_builtin_call`, `optimize_assign`, `optimize_phi`.
- Cleanup: `remove_unused_var`.

## Control Flow
`backprop::execute` follows the four-phase algorithm described in the file header:
1. Compute postorder of CFG blocks and walk each block backwards via `process_block`, building optimistic use information even when some backedge PHIs are not yet processed.
2. Solve a maximal fixed point by repeatedly reprocessing worklist entries whose earlier information may have been too optimistic.
3. Walk `m_vars` in reverse recording order, rewriting definitions based on the final usage information.
4. Walk `m_vars` in original order and delete now-dead statements.

`intersect_uses` is the core transfer function. It initializes to the optimistic identity element, visits all immediate uses of an SSA name, skips unprocessed PHIs during phase 1, computes `subinfo` for each actual use, and intersects the results. If the intersection becomes empty/unhelpful, it short-circuits.

`process_var` compares the newly computed information with any existing map entry:
- new useful info creates a record and may trigger reconsideration of PHI inputs,
- less optimistic useful info updates the record and queues dependent inputs,
- non-useful info removes an existing record and again requeues dependent inputs when needed.

Rewriting is intentionally local and semantics-preserving:
- builtin calls like `cos`, `cosh`, `hypot`, `pow` with even exponents, `negate_mathfn_p` cases, and `copysign` are recognized in `process_builtin_call_use` / `optimize_builtin_call`,
- assignments such as `MULT_EXPR`, `RDIV_EXPR`, and `COND_EXPR` have sign-only operands stripped when allowed,
- PHIs replace eligible arguments with their sign-stripped source unless the incoming edge is abnormal.

`prepare_change` preserves debug information by inserting debug temporaries when necessary and clearing flow-sensitive metadata before mutation. `complete_change` runs generic folding on the changed statement and then calls `update_stmt`.

## Dependencies
The pass depends on SSA and CFG infrastructure, immediate-use iteration, statement folding (`fold_stmt`), tree/gimple mutation helpers, built-in function classification via `case-cfn-macros.h`, and generic pass plumbing from `tree-pass.h`. It also uses `tree-ssa-propagate.h` and debug-info helpers like `insert_debug_temp_for_var_def`.

## Integration Points
This is a standalone GIMPLE optimization pass published through `make_pass_backprop`. `pass_backprop` requires CFG and SSA form and runs only when `flag_ssa_backprop` is enabled. It integrates with GCC's dump system for detailed logs and with standard statement simplification via `fold_stmt`.

## Risks
The pass is intentionally conservative, but the optimistic treatment of unprocessed backedge PHIs is a correctness-sensitive area; the follow-up fixed-point phase is what repairs those assumptions. Another risk is that sign-insensitivity is only modeled for a curated set of builtins and assignment forms, so unsupported operations simply block propagation. The pass also rewrites PHI inputs and assignments in place, making debug-info and SSA metadata maintenance important, which is why `prepare_change`, `complete_change`, and later dead-code cleanup are tightly coupled.

## Test/Build Signals
The file has strong descriptive comments and detailed `TDF_DETAILS` dump output for worklist activity, uses, definitions, rewrites, and deletions. There are no file-local unit tests here, so practical validation comes from pass dumps and any GCC tests exercising `flag_ssa_backprop`.
