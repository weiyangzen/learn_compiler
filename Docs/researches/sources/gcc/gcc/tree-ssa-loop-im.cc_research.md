# Research: sources/gcc/gcc/tree-ssa-loop-im.cc

## Purpose

This file implements GCC's tree-SSA loop invariant motion pass (`lim`). Its job is to analyze statements inside loops, determine which computations are loop-invariant, and hoist profitable or required invariant computations to loop preheaders. In addition to classic scalar invariant motion, it also performs store motion when enabled and includes memory-reference dependence analysis so it can hoist loads only when aliasing and loop-side effects permit. The pass also opportunistically rewrites some expressions, such as reciprocal-based division and certain bit tests, to expose more hoistable invariants.

## Important APIs and data structures

- `struct lim_aux_data`
  Tracks per-statement analysis state:
  - `max_loop`: outermost loop where the statement remains invariant.
  - `tgt_loop`: selected hoist target.
  - `always_executed_in`: outermost loop where execution is guaranteed if entered.
  - `cost`: profitability estimate.
  - `ref`: associated simple memory-reference id.
  - `depends`: defining statements that must move with this statement.
- `lim_aux_data_map`
  Global `hash_map<gimple *, lim_aux_data *>` used to attach `lim_aux_data` to statements during analysis and transformation.
- `class im_mem_ref`
  Canonical description of a memory reference seen in loops. It stores hashed alias-oracle data (`ao_ref mem`), load/store bitmaps per loop, access sites, and a lazily populated dependence cache (`dep_loop`) keyed by `dep_kind` (`lim_raw`, `sm_war`, `sm_waw`) and `dep_state`.
- `memory_accesses`
  Global container holding the memory-reference hash table, reference list, per-loop loaded/stored bitmaps, optional `all_refs_stored_in_loop`, and affine-expansion cache.
- `movement_possibility` / `movement_possibility_1`
  Classify statements as:
  - `MOVE_IMPOSSIBLE`
  - `MOVE_PRESERVE_EXECUTION`
  - `MOVE_POSSIBLE`
  based on side effects, trapping behavior, calls, volatility, abnormal PHIs, and undefined-shift concerns.
- `outermost_invariant_loop`, `determine_max_movement`, `set_level`
  Core analysis helpers that compute the maximal invariant region, reason about dependencies, and recursively force dependent statements to move far enough.
- `loop_invariant_motion_in_fun`
  Main functional entry point for the pass.
- `pass_lim`
  `gimple_opt_pass` registration for pass name `lim`.

## Control flow

`pass_lim::execute` decides whether the pass is running inside the established loop pipeline (`scev_initialized_p ()`). If not, it initializes loop optimizer state, skips work when there is no real loop nest, and then delegates to `loop_invariant_motion_in_fun`.

`loop_invariant_motion_in_fun` drives the whole transformation:
- `tree_ssa_lim_initialize` allocates pass-global maps, bitmaps, and memory-reference tables.
- `mark_ssa_maybe_undefs` prepares SSA state used by movement safety checks.
- `analyze_memory_references` scans loop statements, interns memory references, and records per-loop load/store activity.
- `fill_always_executed_in` computes which blocks are guaranteed to execute when a loop is entered, avoiding illegal hoists of trapping or conditionally executed code.
- `fill_coldest_and_hotter_out_loop` precomputes profile-guided loop placement constraints so invariants are not hoisted into colder regions unnecessarily.
- The function computes reverse postorder and calls `compute_invariantness` per basic block.

`compute_invariantness` is the statement-analysis phase. For each PHI or statement in a loop block it:
- classifies movement safety via `movement_possibility`,
- initializes `lim_aux_data`,
- records `always_executed_in`,
- calls `determine_max_movement` to compute the outermost legal loop,
- estimates cost with `stmt_cost`,
- optionally rewrites divisions to reciprocal form with `rewrite_reciprocal`,
- optionally rewrites certain bit-test idioms with `rewrite_bittest`,
- sets a profitable target loop immediately for expensive statements or, in specific pre-PRE configurations, for always-executed expressions.

`determine_max_movement` is the key legality routine. It:
- starts from either the nearest always-executed loop or the immediate outer loop,
- constrains the target with `get_coldest_out_loop`,
- walks SSA operands and records dependencies with `add_dependency`,
- handles PHIs specially, including diamond-shape validation through `extract_true_false_args_from_phi`,
- consults memory-dependence information for loads via `outermost_indep_loop`,
- rejects cases such as returns-twice calls or non-invariant operands.

If store motion is enabled, `do_store_motion` runs before ordinary hoisting. After that, a fresh RPO traversal calls `move_computations_worker` on each block. That function:
- hoists eligible PHIs by materializing equivalent assignments or conditional expressions on the preheader edge,
- hoists ordinary statements to the target loop preheader,
- rewrites VUSEs against the preheader/header virtual PHIs when moving memory-reading statements,
- resets flow-sensitive information when execution conditions change,
- rewrites undefined arithmetic into defined unconditional form when needed.

Finally, the pass commits queued edge insertions, repairs loop-closed SSA if necessary with `rewrite_into_loop_closed_ssa`, and releases all pass-global memory via `tree_ssa_lim_finalize`.

## Dependencies

This file is tightly coupled to GCC's tree-SSA loop and alias infrastructure:
- Loop framework: `cfgloop.h`, `tree-ssa-loop.h`, `tree-ssa-loop-manip.h`
- SSA maintenance: `ssa.h`, `tree-into-ssa.h`, `tree-ssa.h`
- Scalar evolution and trip-count reasoning: `tree-scalar-evolution.h`, `tree-ssa-loop-niter.h`
- GIMPLE and CFG utilities: `gimple.h`, `gimple-iterator.h`, `tree-cfg.h`, `cfganal.h`
- Alias and memory-reference reasoning: `alias.h`, `ao_ref`, affine expansion support
- Optional transactional-memory restrictions: `trans-mem.h`
- Dumping and debug counters: `gimple-pretty-print.h`, `dbgcnt.h`

Important external helpers include `create_iv`, `rewrite_into_loop_closed_ssa`, `pre_and_rev_post_order_compute_fn`, `flow_loop_nested_p`, `find_common_loop`, `extract_true_false_controlled_edges`, and alias-query support used behind `ref_indep_loop_p` and `refs_independent_p`.

## Integration points

- Registered as `make_pass_lim`, a `GIMPLE_PASS` named `lim`.
- Runs on CFG-form GIMPLE and assumes loop metadata exists; it will initialize/finalize loop optimizer state itself when invoked outside a loop pipeline.
- Cooperates with PRE and unswitching:
  - hoists invariant condition operands aggressively when loop unswitching is enabled,
  - intentionally hoists some always-executed expressions before PRE to preserve range information.
- Relies on downstream SSA update and later loop optimizers to consume the transformed form.
- Store-motion behavior is gated by `flag_move_loop_stores`.
- Uses profile counts to decide whether a preheader is colder than an interior block, affecting final hoist placement.

## Risks

- Hoisting legality depends on subtle execution-preservation checks. Incorrect `ALWAYS_EXECUTED_IN` or memory-dependence results could move trapping loads/calls into unconditional execution.
- Profile-guided placement through `get_coldest_out_loop` can change code layout decisions in non-obvious ways; stale or low-quality profile data may reduce performance.
- Memory-reference canonicalization and alias handling are complex. False independence could miscompile loads or store-motion candidates.
- The pass rewrites arithmetic patterns before hoisting. Those transformations depend on flags such as `flag_unsafe_math_optimizations` and `flag_trapping_math`; mistakes here affect semantics, not just placement.
- The pass uses global temporary state (`memory_accesses`, `lim_aux_data_map`, bitmap obstacks), so initialization/finalization symmetry is critical.

## Test/build signals

- Pass dumping is built in: many branches emit `TDF_DETAILS` diagnostics to `dump_file`, which is the primary signal for verifying hoist decisions, profitability, dependence outcomes, and rewrites.
- `dbg_cnt (gimple_unroll)` is not used here, but the LIM pass does use assertions and SSA repair checks, so GCC checking builds are valuable for validation.
- Key postconditions are:
  - no invalid outstanding edge insertions after `gsi_commit_edge_inserts`,
  - loop-closed SSA restored when `need_ssa_update_p (fun)` is true,
  - loop optimizer state either finalized or SCEV reset depending on pipeline context.
- Practical regression coverage should focus on:
  - trapping and conditionally executed loads/calls,
  - alias-sensitive loads/stores in nested loops,
  - PHI hoisting from diamonds,
  - transactional-memory cases,
  - profile-sensitive hoist placement,
  - reciprocal and bit-test rewrite cases exposed during LIM.
