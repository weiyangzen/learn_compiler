# Research: sources/gcc/gcc/tree-vect-loop-manip.cc

## Purpose
This file implements the loop-structure side of GCC vectorization. It does not analyze whether a loop can be vectorized; instead, it rewrites already-accepted loops so the vectorized form has the right iteration space, masks or lengths, peeled prolog/epilog loops, advanced induction variables, versioning guards, and SSA/debug bookkeeping. In practice it is the file that turns vectorizer decisions into concrete CFG and loop-shape transformations.

## Important APIs/Data Structures
The dominant state carrier is `loop_vec_info`, which provides all vectorization decisions and cached analysis results: vector factor, exits, data references, mask/lens groups, peeling choices, alias/versioning requirements, and epilogue metadata.

Important helper data structures include:
- `adjust_info` and the global `adjust_vec`, which defer debug-statement rewrites when SSA names are replaced during loop cloning or PHI surgery
- `rgroup_controls`, used to represent partial-vector mask or length controls for a register group
- vectors of data-reference and condition metadata accessed through `LOOP_VINFO_*` accessors

Core helper APIs include:
- SSA/debug maintenance: `rename_use_op`, `rename_variables_in_bb`, `adjust_debug_stmts`, `adjust_phi_and_debug_stmts`
- loop-control builders: `vect_set_loop_control`, `add_preheader_seq`, `add_header_seq`
- iteration setup: `vect_set_loop_condition`, `vect_set_loop_condition_partial_vectors`, `vect_set_loop_condition_partial_vectors_avx512`, `vect_set_loop_condition_normal`
- peeling and duplication: `slpeel_tree_duplicate_loop_to_edge_cfg`, `slpeel_add_loop_guard`, `vect_do_peeling`
- IV/data-reference updates: `vect_can_advance_ivs_p`, `vect_update_ivs_after_vectorizer`, `vect_update_inits_of_drs`, `vect_prepare_for_masked_peels`
- runtime-versioning checks: `vect_create_cond_for_niters_checks`, `vect_create_cond_for_align_checks`, `vect_create_cond_for_vla_spec_read`, `vect_create_cond_for_unequal_addrs`, `vect_create_cond_for_lower_bounds`, `vect_create_cond_for_alias_checks`, `vect_loop_versioning`

## Control Flow
The file starts with low-level SSA and debug repair helpers. Whenever loop copies or PHI updates change a reaching definition, the code either rewrites immediate uses directly or records deferred substitutions in `adjust_vec` so debug binds remain dominated by the new definitions.

Loop-condition setup is a major control-flow hub. `vect_set_loop_condition` selects one of three implementations:
- `vect_set_loop_condition_normal` for fixed-step vector loops that handle exactly `VF` scalars each iteration
- `vect_set_loop_condition_partial_vectors` for generic partial-vector loops using mask or length rgroups
- `vect_set_loop_condition_partial_vectors_avx512` for AVX512-style decrementing-IV masked loops

The partial-vector paths compute preheader and header statements, materialize one or more control values per rgroup, build the new latch condition, and update `loop->nb_iterations`. `vect_set_loop_controls_directly` is the core builder for generic partial vectors: it derives total items, per-iteration step, optional skipped items for masked alignment peeling, creates the item-count IV, and fills each group's initial and next controls.

Peeling preparation happens through `vect_gen_prolog_loop_niters`, `vect_prepare_for_masked_peels`, and related helpers. `get_misalign_in_elems` computes run-time misalignment in vector elements from the chosen unaligned data reference, and `vect_update_inits_of_drs` shifts tracked data-reference offsets so the transformed loop body still refers to the correct memory after prolog peeling or masked skipping.

`vect_can_advance_ivs_p` and `vect_update_ivs_after_vectorizer` handle scalar IV continuity when a vector loop is followed by an epilogue. The former proves that induction evolutions are simple enough to advance safely; the latter emits exit-block computations that advance each live IV by the correct number of scalar iterations and rewires the successor PHIs that feed the epilogue path.

`slpeel_tree_duplicate_loop_to_edge_cfg` is the core CFG-cloning primitive. It duplicates a loop onto its entry or exit edge, repairs PHIs and renamed SSA uses, preserves or synthesizes loop-closed SSA values, handles multiple exits, updates dominators, and optionally wires the copy as a continuation of another loop. This routine underpins both prolog/epilog peeling and some versioned-loop layouts.

`vect_do_peeling` is the highest-level orchestration routine in the file. Given a vectorized loop candidate and computed trip-count expressions, it:
- decides whether prolog and/or epilog peeling is required
- resets problematic debug binds before structural rewrites
- optionally computes prolog trip counts from alignment
- duplicates loops for prolog and epilog forms
- installs skip guards for prolog/vector/epilog execution
- updates data-reference starts and trip counts after peeling
- sets new loop conditions for cloned loops
- connects epilogue vectorization metadata when the epilogue itself will be vectorized at a smaller VF

`vect_loop_versioning` is the other top-level orchestrator. It builds a combined run-time condition from profitability, niters assumptions, alignment tests, speculative-read limits, alias checks, unequal-address constraints, lower bounds, and optional `simd if` conditions. It then either reuses an if-conversion-created scalar/vector split or creates a fresh loop version with `loop_version`, inserts the condition-building statements, repairs exit PHIs when versioning creates shared exits, and records scaling and assumption updates.

## Dependencies
The file depends heavily on GCC's CFG, loop, SSA, and scalar-evolution infrastructure:
- CFG and loop manipulation from `tree-cfg.h`, `cfgloop.h`, `cfghooks.h`, and `tree-ssa-loop-manip.h`
- SSA creation, renaming, and maintenance from `ssa.h`, `tree-into-ssa.h`, and `tree-ssa.h`
- scalar evolution and iteration analysis from `tree-scalar-evolution.h` and `tree-ssa-loop-niter.h`
- vectorizer state and utilities from `tree-vectorizer.h`
- optab and vector-mode queries for mask/length operations, permutes, and VL selection
- dominator information for safe debug and PHI rewrites

It also relies on target-dependent concepts such as vector factor shape, mask representation, AVX512-like partial-vector style, endianness, and page-size limits for speculative reads.

## Integration Points
This file is the bridge between vectorizer analysis and concrete transformed loops. Its inputs are `loop_vec_info` decisions produced earlier in the vectorization pipeline, and its outputs are modified CFG/SSA structures that later vector code generation consumes.

Key integration points are:
- data-reference analysis, through `DR_*` fields and `vect_create_addr_base_for_vector_ref`
- vectorized loop bodies, which expect the loop controls, IVs, and peeled copies created here
- epilogue vectorization, where `vect_do_peeling` updates `epilogue_vinfo` to point at the newly cloned loop copy
- if-conversion, where `vect_loop_versioning` can reuse an existing loop split driven by `IFN_LOOP_VECTORIZED_CALL`
- GCC verification machinery, since most routines update dominators, PHIs, LCSSA-style values, and debug binds explicitly instead of relying on a full rebuild

The file also integrates profile data into transformations by scaling block and loop counts whenever guards or versioned paths are introduced.

## Risks
The main risk is structural complexity. This file performs invasive CFG cloning, edge redirection, PHI reconstruction, dominator updates, and selective SSA repair. A missed PHI argument, stale dominator, or unadjusted debug bind can leave the function malformed in ways that are hard to diagnose later.

Another risk is the large number of special cases. Partial vectors, decrementing IVs, AVX512-style masks, early exits, nonlinear inductions, multiple loop exits, masked alignment peeling, epilogue vectorization, and if-conversion reuse all have separate paths. The interactions between those paths are subtle and comments frequently document "for now" restrictions.

Trip-count and overflow handling is a recurring correctness concern. Several routines distinguish between known and unknown niters, counted and uncounted loops, and wrap-safe versus wrap-prone IVs. The control-building logic deliberately uses saturating or pre-increment comparisons in some cases to avoid unsigned wrap bugs.

Compile-time cost is another visible risk. The file contains explicit guardrails to avoid expensive nonlinear-IV peeling and other pathological transformations. It also postpones some debug-statement work through `adjust_vec` to keep rewrites manageable.

Finally, the code assumes close coordination with other vectorizer invariants. Many comments depend on loop exits being in a specific shape, latch blocks being empty, PHI orders matching between original and copied loops, and scalar/vector loop bodies staying equivalent enough for reuse. Any upstream change to those invariants can break this file indirectly.

## Test/Build Signals
The file is rich in built-in validation signals. It contains many `gcc_assert` checks around PHI order, exit structure, dominators, and loop-shape assumptions, plus `checking_verify_dominators` after loop duplication.

It also emits vectorizer dump messages for missed optimizations, chosen peeling, created versioning checks, and new loop exit conditions. Those diagnostics are strong signals that GCC's regression tests for vectorization legality, profitability, and loop-shape rewrites exercise this code.

The most important behavioral surfaces to cover are:
- prolog and epilog peeling for alignment and remainder handling
- masked and partial-vector loop conditions
- nonlinear induction handling and IV advancement
- loop versioning for alias, alignment, niter, speculative-read, and `simd if` conditions
- multiple-exit and early-break loops

Because the file directly manipulates CFG, SSA, and profile counts, successful build and test signals are less about standalone compilation and more about surviving GCC verification after vectorization, plus target-specific regression tests that compare transformed loop behavior against scalar fallbacks.
