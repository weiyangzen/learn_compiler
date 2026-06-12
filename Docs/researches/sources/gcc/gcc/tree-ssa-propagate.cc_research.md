# Research: sources/gcc/gcc/tree-ssa-propagate.cc

## Purpose
`tree-ssa-propagate.cc` implements GCC's generic SSA value propagation engine and the shared substitution/folding utilities built on top of it. The propagation engine is a worklist-driven simulator of executable CFG edges and SSA def-use edges, modeled after SSA-CCP. The second half of the file provides reusable helper logic for replacing uses with propagated values, folding statements and PHIs, cleaning resulting EH/abnormal edges, and fixing up noreturn calls after simplification.

## Important APIs and Data Structures
- Global worklists:
  - `cfg_blocks`: bitmap of executable destination blocks, indexed by CFG order.
  - `ssa_edge_worklist`: bitmap of statements/PHIs whose defining values changed and need revisiting.
  - `bb_to_cfg_order`, `cfg_order_to_bb`, and `uid_to_stmt`: lookup tables connecting block order and statement UID to IR objects.
- `ssa_propagation_engine::simulate_stmt`, `simulate_block`, and `ssa_propagate` are the core engine methods that execute the worklist algorithm declared in the header.
- `add_ssa_edge` propagates definition changes along immediate uses, respecting executable-edge and visited-block constraints.
- `add_control_edge` marks outgoing edges executable and schedules destination blocks.
- `stmt_makes_single_store`, `may_propagate_copy`, `may_propagate_copy_into_stmt`, `replace_exp`, `propagate_value`, `propagate_tree_value`, and `propagate_tree_value_into_stmt` form the shared propagation legality/rewrite layer used by multiple optimization passes.
- `prop_stats_d` collects statistics for constants propagated, copies propagated, and statements folded.
- `substitute_and_fold_engine` default methods are implemented here, but the main traversal is handled by `substitute_and_fold_dom_walker`, a dominator walker that applies replacements, folds statements, queues DCE, and records cleanup work.
- `clean_up_loop_closed_phi` is a specialized helper that removes degenerate loop-closed PHIs at loop exits.

## Control Flow
The propagation engine starts in `ssa_propagation_engine::ssa_propagate`. `ssa_prop_init` allocates worklists, computes a forward CFG order, assigns unique UIDs to PHIs and statements, clears `BB_VISITED`, and clears `EDGE_EXECUTABLE` on all successor edges. It then seeds the algorithm with entry-block successors.

The main loop chooses the earliest pending item between the CFG block worklist and the SSA edge worklist. If a block comes first, `simulate_block` runs:
- PHIs are always simulated.
- On first visit, ordinary statements are simulated in order.
- The block is marked `BB_VISITED`.
- Abnormal/EH successors are conservatively marked executable immediately.
- If exactly one normal successor exists, it is scheduled automatically.

`simulate_stmt` removes the statement from the SSA edge worklist, skips it if the client has already declared it final (`prop_simulate_again_p` false), then dispatches to the client's `visit_phi` or `visit_stmt`. The visitor returns one of three lattice-style results:
- `SSA_PROP_NOT_INTERESTING`: no worklist changes.
- `SSA_PROP_INTERESTING`: propagate the resulting SSA name to uses and, if applicable, schedule a known taken control-flow edge.
- `SSA_PROP_VARYING`: stop simulating this statement in the future, propagate the varying result to uses, and if the statement ends the block, mark all outgoing edges executable.

After each visit, `simulate_stmt` inspects whether any incoming SSA use still depends on a statement that may need re-simulation. If not, it disables future simulation for this statement, shrinking future work.

The second major control-flow path is `substitute_and_fold_engine::substitute_and_fold`. It builds dominator info if needed, walks blocks with `substitute_and_fold_dom_walker`, and in `before_dom_children` performs:
1. PHI simplification by replacing foldable PHI results or PHI arguments.
2. Statement simplification by replacing uses, calling generic `fold_stmt`, calling engine-specific `fold_stmt`, forcing control conditions to match executable-edge knowledge, and recording DCE/EH/abnormal-edge/noreturn cleanup work.
3. Constant propagation into successor PHI arguments through `propagate_into_phi_args`.

After the walk, it runs `simple_dce_from_worklist`, purges dead EH and abnormal call edges, then applies `fixup_noreturn_call` in reverse queued order for statements that became noreturn only after folding.

`clean_up_loop_closed_phi` is separate from the engine loop: it scans loop exit edges when recorded exits are available, and removes trivial loop-closed PHIs by replacing their uses with the sole argument where legal.

## Dependencies
- Core GCC IR and SSA APIs: `tree.h`, `gimple.h`, `ssa.h`, `tree-ssa.h`, `gimple-iterator.h`.
- Folding and cleanup support: `gimple-fold.h`, `tree-cfg.h`, `tree-eh.h`, `tree-cfgcleanup.h`, `tree-ssa-dce.h`.
- Traversal and loop support: `domwalk.h`, `cfgloop.h`, `cfganal.h`.
- Debugging/statistics: `gimple-pretty-print.h`, `dumpfile.h`.

This file does not encode a specific optimization domain itself; instead it provides infrastructure consumed by passes such as CCP, VRP-like passes, and any custom client that subclasses `ssa_propagation_engine` or `substitute_and_fold_engine`.

## Integration Points
- `ssa_propagation_engine` is an abstract interface: clients must implement `visit_stmt` and `visit_phi`, which means the engine integrates by inversion of control rather than hardcoded policy.
- Statement revisitation is wired directly into GCC's def-use chains via `FOR_EACH_IMM_USE_FAST`, so accurate SSA operand information is a prerequisite.
- Folding integrates with generic simplifiers (`fold_stmt`, `update_stmt`, `maybe_clean_or_replace_eh_stmt`, `fixup_noreturn_call`) and dead-code cleanup (`simple_dce_from_worklist`).
- Abnormal-edge and EH bookkeeping integrates tightly with CFG correctness. The file updates `SSA_NAME_OCCURS_IN_ABNORMAL_PHI` when propagations cross abnormal edges and schedules edge purges when calls lose abnormal behavior.
- Loop cleanup integrates with loop metadata via `loops_state_satisfies_p(LOOPS_HAVE_RECORDED_EXITS)` and `get_loop_exit_edges`.

## Risks
- The engine's correctness depends on callers preparing SSA state properly. The file comments explicitly require clearing simulation flags and computing def-use chains before `ssa_propagate`.
- Executability is conservative around abnormal and EH edges. That protects correctness but can reduce precision and may interact unexpectedly with later folding if clients assume stronger edge knowledge.
- Propagation legality is subtle. `may_propagate_copy` blocks rewrites involving abnormal PHIs, non-useless type conversions, virtual operands, and `[[gnu::musttail]]` call results. Bypassing these checks would risk malformed SSA or ABI violations.
- Simplification can structurally change CFG and EH behavior. The walker therefore defers some cleanup and noreturn fixups until after the dominator walk; changing that sequencing would be risky.
- The file contains duplicated lines in the current source snapshot around `visit_stmt`, `stmt_makes_single_store`, and one comment block. Even if this is an artifact of the subset source rather than upstream GCC, it is a notable maintenance/build risk because those duplicates would be invalid in a clean compile.

## Test/Build Signals
- The engine emits detailed dump output under `TDF_DETAILS`, including worklist additions, block simulation, statement simulation, and fold results.
- `substitute_and_fold` records statistics counters `"Constants propagated"`, `"Copies propagated"`, and `"Statements folded"`.
- Numerous assertions check propagation legality, dominance assumptions, and abnormal-edge invariants in checking builds.
- Build prerequisites are explicit in comments: callers should have valid SSA operand/def-use info before using the propagation engine. Failures there would likely manifest as missed propagation, bad worklist scheduling, or assertion failures rather than graceful degradation.
