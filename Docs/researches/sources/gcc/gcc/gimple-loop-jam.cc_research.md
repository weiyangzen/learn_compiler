# Research: sources/gcc/gcc/gimple-loop-jam.cc

## Purpose
`gimple-loop-jam.cc` implements GCC's GIMPLE-level unroll-and-jam optimization pass. The pass targets a perfect two-level loop nest, unrolls the outer loop, and then fuses the duplicated inner loops back together so that statements from adjacent outer iterations execute inside one inner iteration space. The file is focused on legality checks, dependence-driven unroll-factor selection, loop-tree repair after fusion, and pass registration.

## Important APIs and data structures
- `merge_loop_tree (class loop *loop, class loop *old)`: repairs loop ownership after fused blocks and subloops move from `old` into `loop`, then rescans exit edges.
- `bb_prevents_fusion_p (basic_block bb)`: screens outer-loop-only blocks for stores or side effects that would make fusion unsafe.
- `unroll_jam_possible_p (class loop *outer, class loop *loop)`: performs structural and SSA legality checks for an outer/inner loop pair.
- `fuse_loops (class loop *loop)`: splices adjacent inner-loop copies together after outer-loop unrolling, adjusts PHIs, redirects latch edges, and deletes redundant loop descriptors.
- `adjust_unroll_factor (...)`: inspects `data_dependence_relation` distance vectors and shrinks the unroll factor when fusion would violate dependence ordering.
- `tree_loop_unroll_and_jam ()`: top-level transformation driver over innermost loops.
- `class loop`, `basic_block`, `edge`, `tree_niter_desc`, `data_reference`, and `data_dependence_relation`: the core CFG, scalar-evolution, and dependence-analysis structures this pass manipulates.
- `pass_loop_jam` / `make_pass_loop_jam`: pass wrapper exposing the transformation as the `"unrolljam"` GIMPLE pass.

## Control flow
The pass entry point is `pass_loop_jam::execute`, which bails out unless the function has nested loops and the `flag_unroll_jam` gate is enabled. `tree_loop_unroll_and_jam` then iterates over innermost loops only, derives the candidate outer loop, and skips loops optimized for size or nests shallower than depth 2.

For each candidate nest, `unroll_jam_possible_p` enforces a narrow legality envelope: the inner latch must be empty, the loop must have a single exit, the nest must be perfect, the inner loop header must be dominated by the outer latch, the inner trip count must be outer-loop invariant and nonzero, values produced by the inner loop must not feed uses that stay inside the outer loop, and inner-loop PHIs must either be virtual or simple induction variables with outer-invariant base and step.

If structure looks legal, `tree_loop_unroll_and_jam` computes data references and dependence relations for the outer loop nest. `adjust_unroll_factor` scans each dependence distance vector, rejecting unknown write-related dependences, limiting unrolling when fusion could collapse a non-read dependence to `(0,0)`, and separately tracking when unroll-and-jam can remove a memory reference profitably. The pass combines that legality ceiling with profitability parameters such as `param_unroll_jam_min_percent` and `param_unroll_jam_max_unroll`, then checks `can_unroll_loop_p`.

When a loop qualifies, the pass runs `tree_unroll_loop` on the outer loop, calls `fuse_loops` on the duplicated inner loops, requests CFG cleanup, and runs RPO value numbering on the transformed region. At the end, if any loop changed, the file forces dominator invalidation, CFG cleanup, loop-invariant motion, LCSSA rewrite, and scalar-evolution reset.

## Dependencies
- Loop analysis and mutation: `cfgloop.h`, `tree-ssa-loop.h`, `tree-ssa-loop-manip.h`, `tree-ssa-loop-niter.h`, `tree-ssa-loop-ivopts.h`.
- Dependence analysis: `tree-data-ref.h`, `tree-vectorizer.h`.
- Scalar evolution and invariance checks: `tree-scalar-evolution.h`.
- CFG and dominance maintenance: `tree-cfg.h`, `cfghooks.h`, `tree-cfgcleanup.h`.
- SSA and VN maintenance: `ssa.h`, `tree-ssa.h`, `tree-ssa-sccvn.h`.
- Core GIMPLE inspection/editing: `gimple.h`, `gimple-iterator.h`.

## Integration points
- Uses global loop infrastructure such as `loops_list`, `single_exit`, `loop_latch_edge`, `loop_preheader_edge`, and `delete_loop`.
- Relies on dependence-analysis results produced by `compute_data_dependences_for_loop`.
- Delegates cloning to generic loop machinery via `tree_unroll_loop`.
- Repairs and simplifies the result with `do_rpo_vn`, `cleanup_tree_cfg`, `loop_invariant_motion_in_fun`, `rewrite_into_loop_closed_ssa`, and `scev_reset`.
- Registers itself as a GIMPLE optimization pass named `"unrolljam"` and therefore plugs into GCC's standard tree-pass pipeline rather than being a standalone utility.

## Risks
- The transformation is intentionally conservative; missing one of the structural preconditions would risk semantic reordering, especially for loop-carried memory dependences.
- `adjust_unroll_factor` contains subtle reasoning around distance vectors and inner-loop invariance. Errors there would create silent miscompiles rather than obvious CFG breakage.
- `fuse_loops` assumes PHIs in duplicated loop headers correspond positionally and that unrolling has already repaired outgoing SSA uses correctly.
- The pass performs several post-transform maintenance steps conditionally through `todo` flags; skipping one can leave stale dominance, CFG, SSA, or SCEV state for later passes.
- Profitability is heuristic and parameter-driven, so code-size regressions remain possible when users force aggressive settings.

## Test/build signals
- `pass_data_loop_jam` declares a `GIMPLE_PASS` named `"unrolljam"` with `PROP_cfg` required and no properties provided or destroyed, which is a clear pipeline integration signal.
- `pass_loop_jam::gate` depends on `flag_unroll_jam`, so build or test coverage for this file needs that optimization flag enabled.
- The file asserts `scev_initialized_p ()`, so any test that reaches the pass must do so after scalar-evolution setup.
- Debug dumping is wired through `dump_enabled_p`, `dump_printf_loc`, and `dump_data_dependence_relations`, giving a built-in signal path for optimization tests that verify pass decisions.
- Successful transforms request CFG cleanup and SSA/SCEV refresh; failures return `0`, so pass-manager stability tests should watch both optimization remarks and post-pass IR consistency.
