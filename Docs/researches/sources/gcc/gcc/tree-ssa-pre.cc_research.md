# Research: sources/gcc/gcc/tree-ssa-pre.cc

## Purpose
`tree-ssa-pre.cc` implements GCC's SSA-based redundancy elimination pass around value numbering. Despite the filename, it handles three related optimizations on GIMPLE SSA form: full redundancy elimination (FRE), partial redundancy elimination (PRE), and code hoisting. The pass uses SCCVN/RPO value numbering results to reason about expression equivalence, computes availability and anticipatability dataflow sets, inserts computations where needed to make expressions fully redundant, then delegates the final replacement/removal phase to value-number-based elimination.

## Important APIs and Data Structures
- `pre_expr_kind`, `pre_expr_union`, and `pre_expr_d` define the canonical PRE expression abstraction. Expressions can be `NAME`, `NARY`, `REFERENCE`, or `CONSTANT`, each with a global `id`, `value_id`, and source location.
- `expressions`, `expression_to_id`, `name_to_id`, and `next_expression_id` implement global numbering for PRE expressions so bitmap sets can operate on compact integer ids instead of full trees.
- `value_expressions` and `constant_value_expressions` map SCCVN `value_id`s back to one or more representative PRE expressions.
- `bitmap_set` stores unordered dataflow sets with separate bitmaps for expression ids and value ids. This split lets the pass intersect by value while retaining a usable representative expression.
- `bb_bitmap_sets` attached through block `aux` storage hold per-basic-block sets such as `EXP_GEN`, `PHI_GEN`, `TMP_GEN`, `AVAIL_OUT`, `ANTIC_IN`, `PA_IN`, `NEW_SETS`, and translation caches.
- Expression constructors `get_or_alloc_expr_for_name`, `get_or_alloc_expr_for_nary`, and `get_or_alloc_expr_for_reference` intern expressions and preserve SCCVN value identity.
- Core analysis and transform routines are `compute_avail`, `compute_antic`, `compute_partial_antic_aux`, `insert`, `do_pre_regular_insertion`, `do_pre_partial_partial_insertion`, `do_hoist_insertion`, `init_pre`, `fini_pre`, and `pass_pre::execute`.
- `inserted_exprs` tracks SSA names introduced by PRE so later dead code cleanup can target only pass-generated artifacts.
- `pass_pre` is the GIMPLE pass wrapper registered through `make_pass_pre`.

## Control Flow
`pass_pre::execute` is the pass entry. It initializes loop state, splits insertion edges, initializes scalar evolution, computes dominators, and runs RPO VN (`run_rpo_vn`). After `init_pre`, it installs `pre_valueize` as a VN valueization hook so ANTIC computation can reinterpret names using currently valid leaders.

The main optimization phase is gated by CFG size. For functions with fewer than 4000 basic blocks, the pass runs:
1. `compute_avail(fun)`: walks the dominator tree forward. It seeds entry-block availability with default defs, records PHI-generated names, scans statements, builds local generation sets, and tracks side-effect/trapping constraints (`BB_MAY_NOTRETURN`, live VOPs) so only safe expressions enter `EXP_GEN`.
2. `compute_antic()`: solves a backward anticipatability problem. `compute_antic_aux` builds `ANTIC_OUT` from successor `ANTIC_IN` sets with phi translation, prunes clobbered memory expressions, subtracts temporary kills, unions local generation, and iterates to a fixpoint. If partial-partial PRE is enabled, `compute_partial_antic_aux` computes `PA_IN` while ignoring DFS backedges to avoid nontermination on recurrences.
3. `insert()`: iterates in RPO over blocks, propagates `NEW_SETS` from dominators into descendant `AVAIL_OUT`, then tries insertion strategies. `do_pre_regular_insertion` handles ordinary partial redundancy by translating the candidate expression through each predecessor, checking availability leaders, and inserting on missing paths. `do_pre_partial_partial_insertion` handles partially anticipated cases when all predecessors already make the value available. After PRE insertion stabilizes, `do_hoist_insertion` scans blocks with multiple successors and inserts upward when ANTIC/AVAIL conditions identify profitable hoists.

After insertion, the pass removes fake exit edges, commits edge inserts, records statistics, and calls `eliminate_with_rpo_vn(inserted_exprs)` to fold/eliminate fully redundant computations. It then tears down PRE state, finalizes SCEV/loop optimizers, performs CFG cleanup if requested, runs `simple_dce_from_worklist(inserted_exprs)` to delete dead pass-generated code, performs tail merging, frees RPO VN state, and finally updates virtual SSA.

## Dependencies
- GCC middle-end IR and CFG infrastructure: `tree.h`, `gimple.h`, `gimple-iterator.h`, `tree-cfg.h`, `tree-eh.h`, `ssa.h`, `tree-ssa.h`, `tree-dfa.h`, `domwalk.h`, `cfgloop.h`.
- Value numbering and scalar analysis: `tree-ssa-sccvn.h`, `tree-scalar-evolution.h`, `gimple-range.h`.
- Cleanup and follow-on transforms: `tree-ssa-dce.h`, `tree-cfgcleanup.h`, `tree-into-ssa.h`, `alias.h`.
- Support utilities include bitmap/allocator infrastructure, debug counters, and CFG analysis helpers.

The file depends especially on SCCVN contracts: `VN_INFO(name)->value_id`, `vn_reference_lookup_*`, `vn_nary_op_lookup_*`, `run_rpo_vn`, `eliminate_with_rpo_vn`, and `free_rpo_vn`. PRE is therefore not an isolated optimization; it is an insertion layer built on top of existing value-number equivalence classes.

## Integration Points
- Consumes value numbering state produced by SCCVN and exposes `pre_valueize` through the global `vn_valueize` hook during ANTIC computation.
- Requires and refreshes dominance, loop, and SCEV state (`calculate_dominance_info`, `loop_optimizer_init/finalize`, `scev_initialize/finalize`).
- Mutates the CFG by splitting edges before insertion, committing edge-insert sequences, removing fake exit edges, cleaning CFG, and tail merging afterward.
- Hands off dead code cleanup to `simple_dce_from_worklist` and relies on `update_ssa(TODO_update_ssa_only_virtuals)` after tail merging damages virtual SSA.
- Honors optimization policy flags: `flag_tree_pre`, `flag_tree_partial_pre`, `flag_code_hoisting`, speed-vs-size profitability checks, and `dbg_cnt(treepre_insert)`.

## Risks
- The file itself documents remaining quadratic behavior in `AVAIL_OUT` memory usage and notes slow insertion on very large CFGs; the explicit `< 4000` basic-block guard reflects that risk.
- ANTIC and partial ANTIC rely on phi translation and mixed value/expression representations. Several comments note non-convergence hazards and special cleanup ordering, indicating this is sensitive fixed-point logic.
- Memory and trap modeling are conservative but fragile. The pass avoids hoisting/tracking expressions across clobbers, punning float loads, abnormal edges, and blocks that may not return, because getting those wrong can cause correctness bugs.
- PRE may introduce dead code when PHIs are skipped or value numbering is imperfect; the explicit post-pass DCE is not optional cleanup but part of correctness/performance containment.
- Tail merging and CFG cleanup invalidate SSA structures, so downstream passes rely on the manual update sequence staying consistent.

## Test/Build Signals
- The pass emits statistics counters and histograms such as `"Insertions"`, `"PA inserted"`, `"HOIST inserted"`, `"New PHIs"`, `"compute_antic iterations"`, and `"insert iterations"`. These are useful runtime signals when validating behavior on GCC dumps or instrumentation builds.
- Detailed debugging output is guarded by `dump_file` and `TDF_DETAILS`, with set dumps for `EXP_GEN`, `PHI_GEN`, `TMP_GEN`, `AVAIL_OUT`, `ANTIC_IN`, `PA_IN`, and insertion/hoisting decisions.
- The code contains many `gcc_assert` and `gcc_checking_assert` checks around iteration ordering, overflow, abnormal edges, and convergence assumptions, so checking-enabled builds should catch structural misuse early.
- Buildwise, the pass is compiled as part of the GIMPLE optimization pipeline and requires the surrounding GCC middle-end analysis infrastructure to be available and internally consistent; there is no standalone unit-test surface in this file.
