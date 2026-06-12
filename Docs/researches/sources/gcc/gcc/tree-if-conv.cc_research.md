# Research: sources/gcc/gcc/tree-if-conv.cc

## Purpose

`tree-if-conv.cc` implements GCC's tree-level loop if-conversion pass. Its main job is to turn control-flow-driven loop bodies into predicated straight-line GIMPLE that the vectorizer can consume, especially for loops with internal conditionals. In addition to classic if-conversion, it can:

- analyze loop legality for if-conversion,
- version loops when runtime guards are needed,
- lower certain bitfield accesses to forms the vectorizer can handle,
- rewrite trapping or undefined operations into predicated/defined forms,
- merge loop basic blocks after predicates have been materialized.

The pass is exposed through `tree_if_conversion` and wrapped by `pass_if_conversion`, which runs over loops in a function when loop if-conversion is enabled.

## Important APIs And Data Structures

### Global state used during one conversion attempt

- `static bool need_to_predicate`
  Tracks whether some originally conditional operations must remain semantically conditional after CFG flattening, typically due to traps, stores, or predicated calls.
- `static bool need_to_rewrite_undefined`
  Tracks whether always-executed forms would introduce undefined behavior unless rewritten to defined unconditional operations.
- `static bool any_complicated_phi`
  Marks the presence of PHIs that need more complex predication support, especially PHIs with more than two arguments that cannot be reduced to a simple two-way select.
- `static bool need_to_lower_bitfields`
  Marks that bitfield loads/stores should be lowered before vectorization.
- `static bool need_to_ifcvt`
  Marks that the loop actually contains internal control flow worth converting.
- `static basic_block *ifc_bbs`
  Holds the loop body in the pass's custom if-conversion order: BFS plus predecessor-before-successor constraints.
- `static vec<std::pair<tree, tree>> redundant_ssa_names`
  Records SSA names whose uses can be replaced after conditional-call rewriting and PHI predication cleanup.

### Predicate tracking

- `struct bb_predicate`
  Attached to `bb->aux` for blocks inside the candidate loop.
  - `tree predicate`: boolean condition under which the block executes.
  - `gimple_seq predicate_gimplified_stmts`: cached gimplification sequence needed to materialize nontrivial predicates.
  - `unsigned no_predicate_stmts`: count of statements in that gimplified sequence.

Helper APIs around it include:

- `bb_has_predicate`
- `bb_predicate`
- `set_bb_predicate`
- `bb_predicate_gimplified_stmts`
- `add_bb_predicate_gimplified_stmts`
- `init_bb_predicate`
- `reset_bb_predicate`
- `free_bb_predicate`

These helpers are central because the pass first computes predicate expressions abstractly, then later inserts the GIMPLE required to realize them.

### Data-reference safety tracking

- `struct ifc_dr`
  Stored in `data_reference->aux` during legality analysis.
  - `rw_unconditionally`
  - `w_unconditionally`
  - `written_at_least_once`
  - `rw_predicate`
  - `w_predicate`
  - `base_w_predicate`

Supporting maps:

- `innermost_DR_map`
  Maps `innermost_loop_behavior` to a representative `data_reference_p`.
- `baseref_DR_map`
  Maps base objects to a representative `data_reference_p`.

These let the pass prove that unconditionalized memory accesses are safe, either because the same access pattern is already unconditional or because bounds/writeability facts make the transformation safe.

### Conversion and predication helpers

- `fold_or_predicates`, `fold_build_cond_expr`
  Build or simplify boolean combinations and select-like expressions.
- `ifc_temp_var`
  Creates temporary SSA names inserted before a chosen iterator.
- `ifcvt_memrefs_wont_trap`
  Determines whether unconditionalized memory references remain safe.
- `ifcvt_can_use_mask_load_store`
  Recognizes loads/stores that can become `IFN_MASK_LOAD`/`IFN_MASK_STORE`.
- `ifcvt_can_predicate`
  Recognizes statements that can become conditional internal functions or masked operations.
- `predicate_load_or_store`
  Rewrites scalar memory ops into masked internal calls.
- `predicate_rhs_code`
  Rewrites arithmetic/builtin operations into conditional internal calls and identifies redundant follow-up `COND_EXPR` users.

### Top-level pass entry points

- `unsigned int tree_if_conversion(class loop *, vec<gimple *> * = NULL)`
  Attempts if-conversion and/or bitfield lowering for one loop, with optional tracking of inserted runtime-predicate calls.
- `pass_if_conversion::gate`
  Enables the pass when loop vectorization and loop if-conversion settings warrant it.
- `pass_if_conversion::execute`
  Iterates loops, calls `tree_if_conversion`, then performs CFG and SSA cleanup.

## Control Flow

### 1. Candidate setup

`tree_if_conversion` resets per-attempt globals, decides whether aggressive handling is allowed for pragma-forced vectorization, and may split critical edges before analysis. It then computes `ifc_bbs` with `get_loop_body_in_if_conv_order`.

That ordering is stricter than plain BFS: a block is emitted only after all predecessors have been visited. This ensures predicate propagation and later block merging see a consistent forward order.

### 2. Legality analysis

If the loop has more than two nodes and a single exit, `if_convertible_loop_p` drives legality checks:

- rejects non-innermost loops,
- rejects trivial loops,
- rejects loops whose header exits directly,
- delegates to `if_convertible_loop_p_1`.

`if_convertible_loop_p_1`:

- checks each block with `if_convertible_bb_p`,
- builds temporary post-dominator info over the loop region,
- computes block predicates with `predicate_bbs`,
- gathers data references and annotates them with `ifc_dr`,
- checks statements in conditionally executed blocks via `if_convertible_stmt_p`,
- checks PHIs via `if_convertible_phi_p`.

Statement legality is type-specific:

- assignments must be register-type results, non-volatile, non-abnormal, and either nontrapping or mask-predicateable,
- switches are only accepted when all non-default labels converge equivalently,
- calls are only accepted when they are mask-predicateable, known safe/internal, or have SIMD inbranch clone support.

This stage also sets `need_to_predicate`, `need_to_rewrite_undefined`, and `any_complicated_phi`, which shape later rewriting.

### 3. Optional bitfield lowering and loop versioning

When vectorization is active, `bitfields_to_lower_p` scans for accesses that need lowering. If bitfield lowering, predication, or complicated PHIs require runtime guards, `tree_if_conversion` versions either the loop itself or a suitable outer loop using `version_loop_for_if_conversion`.

This is a major integration step: the pass intentionally creates vectorized and non-vectorized loop copies when it lacks a cost model or when correctness/runtime checks require separation.

### 4. Structural rewrite

If actual if-conversion is needed, `combine_blocks` performs the transformation:

- clears flow-sensitive metadata on defs in predicated blocks,
- removes `GIMPLE_COND`, `GIMPLE_LABEL`, and accepted `GIMPLE_SWITCH` nodes with `remove_conditions_and_labels`,
- inserts cached predicate computation sequences with `insert_gimplified_predicates`,
- rewrites PHIs into scalar selects or more complex predicated forms with `predicate_all_scalar_phis`,
- predicates statements with `predicate_statements` when required,
- frees predicate metadata,
- merges loop blocks into the header-oriented superblock structure.

`predicate_statements` is the core statement rewrite stage. For each predicated block it:

- skips blocks with true predicates,
- canonicalizes `TRUTH_NOT_EXPR` predicates via `swap`,
- builds reusable mask values keyed by scalar bit-size,
- rewrites predicable loads/stores to `IFN_MASK_LOAD` or `IFN_MASK_STORE`,
- rewrites predicable operations and builtins to conditional internal functions,
- rewrites undefined-but-now-unconditional statements into defined forms,
- converts ordinary conditional stores into `COND_EXPR`-based unconditional stores,
- converts SIMD-clone-capable calls into `IFN_MASK_CALL`.

### 5. Cleanup and follow-on optimization

After block combination:

- `redundant_ssa_names` replacements are applied,
- `do_rpo_vn` performs local value numbering on the loop body,
- `ifcvt_local_dce` removes dead predicate computations,
- `ifcvt_hoist_invariants` hoists invariants to the chosen insertion edge,
- the pass returns `TODO_cleanup_cfg`.

At pass-manager level, `pass_if_conversion::execute` then:

- frees scalar-evolution/niter state if anything changed,
- runs `cleanup_tree_cfg`,
- requests/executes SSA updates,
- validates bookkeeping for inserted loop-predicate calls and folds them false if their loop mapping became invalid.

## Dependencies

The file depends heavily on GCC middle-end infrastructure rather than local helpers only.

### IR and CFG infrastructure

- `gimple.h`, `gimple-iterator.h`, `gimple-fold.h`, `gimple-pretty-print.h`
- `tree-cfg.h`, `cfghooks.h`, `cfganal.h`, `tree-cfgcleanup.h`
- `ssa.h`, `tree-into-ssa.h`, `tree-ssa.h`, `tree-ssa-sccvn.h`, `tree-ssa-dse.h`

These provide statement inspection, insertion/replacement, dominance, CFG manipulation, and post-transform cleanup.

### Loop and scalar-evolution analysis

- `cfgloop.h`
- `tree-ssa-loop.h`
- `tree-ssa-loop-niter.h`
- `tree-scalar-evolution.h`
- `tree-ssa-loop-ivopts.h`

These are used for loop structure checks, exit reasoning, iteration counts, and array-bound proofs.

### Data-reference and vectorizer hooks

- `tree-data-ref.h`
- `tree-vectorizer.h`
- `internal-fn.h`
- `optabs-tree.h`

These support memory-reference legality checks plus conversion to internal masked/conditional operations that the vectorizer understands.

### Folding, gimplification, and target hooks

- `fold-const.h`
- `gimplify.h`, `gimplify-me.h`
- `expr.h`, `expmed.h`
- `langhooks.h`

These are used for predicate simplification, operand gimplification, and target-driven else-value selection for conditional internal functions.

### Call graph and SIMD clone metadata

- `cgraph.h`

Needed to detect functions with SIMD inbranch clones that can be expressed as masked calls.

## Integration Points

### With the loop vectorizer

This file is primarily a feeder pass for vectorization. Integration points include:

- `flag_tree_loop_vectorize`, `loop->force_vectorize`, and `loop->dont_vectorize` gating,
- generation of `IFN_MASK_LOAD`, `IFN_MASK_STORE`, `IFN_MASK_CALL`, and other conditional internal functions,
- bitfield lowering chosen specifically because the vectorizer expects simpler forms,
- loop versioning that isolates a vectorizable if-converted copy from a conservative fallback copy.

### With loop versioning/runtime checks

`version_loop_for_if_conversion` creates guarded clones, and `tree_if_conversion` preserves a `preds` vector so later bookkeeping can reconcile inserted runtime predicate calls with the final loop graph.

### With SSA and value-numbering maintenance

Because the pass rewrites statements, edges, and PHIs aggressively, it relies on:

- explicit flow-sensitive reset of SSA defs,
- `cleanup_tree_cfg`,
- `update_ssa`,
- `do_rpo_vn`,
- local dead-code elimination.

### With dominance and regional analysis

The pass computes both dominators and region-local post-dominators. Post-dominance is important for simplifying join-block predicates using control-dependence equivalence.

## Risks

### Correctness risks

- The pass unconditionalizes formerly conditional statements, so memory safety proofs are subtle. The `ifcvt_memrefs_wont_trap` logic depends on data-reference canonicalization, unconditional-access aggregation, and array-bound proofs; gaps here could introduce traps or races.
- Predication support is intentionally limited. If a trapping or side-effecting statement cannot map to masked/conditional internal forms, the loop must be rejected. Extending GIMPLE forms without updating this file is risky.
- Predicate caching in `bb->aux` is temporary shared state. Any missed cleanup would corrupt later passes. The file explicitly asserts that no `bb->aux` remains after execution.
- PHI conversion is complex, especially for reductions and multi-argument PHIs. `any_complicated_phi` acts as a guardrail, but these patterns remain higher risk than simple two-way selects.

### Maintenance risks

- The file uses many global statics for one conversion attempt. That keeps call signatures small but makes the control flow stateful and easier to break during refactors.
- Legality and transformation logic are interleaved through flag-setting side effects (`need_to_predicate`, `need_to_rewrite_undefined`, `any_complicated_phi`), so local edits can have distant behavior changes.
- The accepted statement set in `get_loop_body_in_if_conv_order` must stay aligned with later cleanup such as `ifcvt_local_dce`; the file comment explicitly warns about this coupling.

### Performance risks

- The pass has no real profitability model and often versions loops by default. That can increase code size and compile-time even when the vectorizer gains little.
- Predicate insertion and mask creation may increase register pressure; the code tries to mitigate this by choosing insertion points carefully, but pressure remains workload-dependent.

## Test/Build Signals

### Signals visible in the source

- The file contains explicit references to GCC tests such as `gcc.dg/fold-bopcond-1.c`, indicating known canonicalization edge cases around condition folding.
- Extensive `dump_file` and `TDF_DETAILS` logging provide a built-in trace surface for pass-specific regression debugging.
- `dbg_cnt (if_conversion_tree)` means the pass can be selectively disabled for debug-count-based testing and bisection.
- `gcc_assert` coverage is substantial around predicate lifetime, dominance assumptions, DR bookkeeping, and final `bb->aux` cleanup, which gives good checking-build signals.

### Practical build/test implications

- Checking builds are particularly valuable because they validate temporary predicate attachment and SSA/CFG invariants after aggressive rewrites.
- Regressions are likely to surface in vectorizer tests, loop versioning tests, scalar-evolution-sensitive tests, and target-specific masked operation tests.
- Because the pass introduces internal functions and CFG cleanup work, failures may appear downstream in vectorization or SSA update stages rather than at the initial rewrite site.
