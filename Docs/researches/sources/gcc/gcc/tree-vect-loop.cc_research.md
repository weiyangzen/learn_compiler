# Research: sources/gcc/gcc/tree-vect-loop.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_75b1696c53c8_0001: lines 1-7400
- chunk_6d02e7e26b0e_0002: lines 7401-11831

## Synthesized Findings

### chunk_75b1696c53c8_0001 lines 1-7400

# Chunk Research: chunk_75b1696c53c8_0001

Source path: `sources/gcc/gcc/tree-vect-loop.cc`
Line range: 1-7400

## Scope

This chunk covers the opening 7,400 lines of GCC's loop vectorizer implementation. It includes the file-level overview, most loop-vectorization analysis orchestration, loop-form and iteration-count analysis, scalar-cycle/reduction recognition, partial-vector policy, loop-vectorization mode selection, vectorization profitability modeling, reduction cost modeling, reduction epilogue construction, fold-left lowering, lane-reducing operation analysis, and the beginning of `vectorizable_reduction`. The chunk ends in the middle of `vectorizable_reduction`, immediately after restoring the canonical reduction code and entering order-safety checks.

## Public And Internal APIs Visible In This Chunk

- `vec_init_loop_exit_info(class loop *loop)`: exported helper that chooses the main loop exit. It prefers an analyzable counting-IV exit for multiple-exit loops, rejects unhandled exits without conditions, and falls back to the exit from the latch predecessor for uncounted loops.
- `_loop_vec_info::_loop_vec_info(class loop *, vec_info_shared *)` and `_loop_vec_info::~_loop_vec_info()`: construct and destroy loop vectorization state. The constructor enumerates loop basic blocks, registers PHIs and statements in vectorizer metadata, and records OpenMP SIMD `if` conditions from `.GOMP_SIMD_LANE`. The destructor releases block arrays, mask/length rgroups, cached IV expression maps, scan maps, cost objects, and reduction info.
- `release_vec_loop_controls(vec<rgroup_controls> *)`: frees nested `rgroup_controls::controls` vectors and the parent vector. Used for both masks and lengths.
- `cse_and_gimplify_to_preheader(loop_vec_info, tree)`: canonicalizes non-invariant expressions into loop-preheader temporaries with per-loop caching through `ivexpr_map`.
- `vect_min_prec_for_max_niters(loop_vec_info, unsigned int)`: computes the minimum unsigned precision needed to represent `max_niters * factor`, using the loop niter type and `max_loop_iterations`.
- `vect_analyze_loop_form(class loop *, gimple *, vect_loop_form_info *)`: validates loop CFG shape and records exit conditions, assumptions, and iteration counts needed to create `loop_vec_info`.
- `vect_create_loop_vinfo(class loop *, vec_info_shared *, const vect_loop_form_info *, loop_vec_info)`: creates and seeds a `_loop_vec_info` from loop-form analysis, including niter state, condition statement metadata, main exit, early-break flags, and inner-loop cost factor.
- `vect_analyze_loop(class loop *, gimple *, vec_info_shared *)`: main visible analysis entry point in this chunk. It validates the loop nest, analyzes loop form, iterates target vector modes, chooses a main-loop vectorization plan, and optionally searches vectorized epilogue plans.
- `reduction_fn_for_scalar_code(code_helper, internal_fn *)`: maps scalar reduction operations (`PLUS_EXPR`, `MAX_EXPR`, `MIN_EXPR`, bit reductions, FMIN/FMAX, etc.) to internal reduction functions, returning `IFN_LAST` for supported reductions that lack a direct IFN.
- `neutral_op_for_reduction(tree, code_helper, tree, bool)`: returns neutral elements for supported reduction operators, including signed-zero-sensitive floating additions and initial-value-dependent min/max reductions.
- `needs_fold_left_reduction_p(tree, code_helper)`: determines whether changing reduction order is unsafe and therefore requires fold-left/in-order lowering, especially for floating arithmetic without associative math, trapping/undefined-overflow integral cases, and saturating fixed-point types.
- `check_reduction_path(...)`: overloaded reduction-path validator. The internal overload walks SSA uses from the latch argument back to the PHI, validates the operation chain and operand positions, and records path entries and reduction code. The public overload checks for a specific `tree_code`.
- `vect_get_known_peeling_cost(loop_vec_info, int)`: returns scalar-cost contribution for known prologue and epilogue peeling, including branch costs for unknown niters.
- `info_for_reduction(loop_vec_info, slp_tree)`: returns per-cycle `vect_reduc_info` from `loop_vinfo->reduc_infos`.
- `vectorizable_lane_reducing(loop_vec_info, stmt_vec_info, slp_tree, stmt_vector_for_cost *)`: analyzes lane-reducing reduction operations such as dot-product, widen-sum, and SAD-like patterns, records costs, and marks the SLP node as reduction-transformable.
- `vectorizable_reduction(...)`: begins analysis for vectorizable reductions and nested cycles. The implementation continues beyond this chunk.

## Main Control Flow

The chunk starts with scalar cycle classification. `vect_analyze_scalar_cycles_1` first scans header PHIs for simple induction variables through scalar evolution (`vect_is_simple_iv_evolution`) and, for same-loop cases, a limited nonlinear-IV recognizer (`vect_is_nonlinear_iv_evolution`) that accepts integer negate, multiply, and shifts by constants. PHIs that are not inductions are deferred to a worklist, where the function identifies simple reductions, double reductions, nested cycles, and first-order recurrences. `vect_analyze_scalar_cycles` applies this to the current loop and, for outer-loop vectorization, its inner loop.

Loop shape analysis is centered on `vect_analyze_loop_form`. It selects a main exit with `vec_init_loop_exit_info`, rejects unsupported internal control flow, requires scalar-evolution PHIs, checks innermost or doubly nested outer-loop forms, enforces empty latch blocks, rejects abnormal exits, and gathers loop exit conditions plus niter expressions with `vect_get_loop_niters`. Symbolic niter assumptions are preserved for runtime versioning unless they are impossible or zero.

The main loop analysis sequence is `vect_analyze_loop` -> `vect_analyze_loop_1` -> `vect_analyze_loop_2`. `vect_analyze_loop_2` performs the core pipeline: data-reference discovery, data-reference analysis, scalar-cycle classification, pattern recognition, access analysis, statement relevance marking, dependence analysis, scalar cost calculation, SLP analysis and SLP decision, fixed-VF SLP optimization, alignment and runtime alias pruning, optional alignment enhancement, SLP operation support checks, partial-vector feasibility checks, epilogue-loop feasibility checks, and final profitability analysis. It can retry from the SLP stage using forced single-lane SLP after some failures, carefully rolling back SLP instances, alias checks, cost state, masks/lens, peeling flags, and scan-map state.

Vector-mode selection in `vect_analyze_loop` asks the target for `autovectorize_vector_modes`, tries an autodetected mode first, optionally compares costs across modes, honors `simdlen`, and caches vectorization factors per mode to avoid redundant epilogue analysis. If the main loop requires niter peeling and policy allows it, the code searches for vectorized epilogue loops, possibly using target-suggested epilogue modes and masked/unmasked preferences. It then propagates the smallest usable versioning threshold back to the main loop.

Reduction handling has a recognition phase and a lowering phase. `vect_is_simple_reduction` validates a PHI/latch cycle, rejects unexpected uses, detects nested cycles and double reductions, and delegates expression-chain validation to `check_reduction_path`. Later helpers model and emit reduction initialization and epilogue code. `vect_create_epilog_for_reduction` creates loop-closed vector PHIs, reduces vector partial results by direct IFNs, vector shifts, scalar extraction, conditional-reduction index tracking, or direct SLP reduction, applies initial-value adjustments, records reusable accumulators for epilogue loops, and replaces scalar loop-exit PHI uses with reduced scalar results.

The chunk ends while `vectorizable_reduction` is still analyzing the reduction operation. Before the boundary it handles nested-cycle PHIs, double-reduction outer/inner PHI routing, reduction-chain traversal through SLP children and conversions, lane-reducing type selection, relevance/live checks, operand validation, condition-reduction simplifications (`EXTRACT_LAST_REDUCTION`, integer-induction condition reductions, and constant condition reductions), and setup for epilogue support/order-safety checks.

## State And Data Structures

- `loop_vec_info` is the central mutable state. This chunk initializes and mutates niter fields, assumptions, main/early exits, vectorization factor, max VF, vector mode, partial-vector style, mask and length rgroups, alignment/peeling flags, versioning thresholds, cost models, SLP instances, reduction metadata, reusable accumulators, and epilogue links.
- `stmt_vec_info` records per-statement classification. This chunk sets `STMT_VINFO_DEF_TYPE` for inductions, reductions, double reductions, nested cycles, first-order recurrences, and loop conditions. It also records reduction definitions, reduction codes, reduction operand indices, loop-PHI evolution base/step/type, vector types, live/relevant state, and pattern relationships.
- `vect_reduc_info` carries reduction-specific state: type, code, IFN, vector type, initial values, scalar results, neutral operands, epilogue adjustments, reused accumulator pointers, and induction-condition sentinels.
- `vec_loop_masks` and `vec_loop_lens` collect partial-vector controls. This chunk builds `rgroup_controls` for WHILE_ULT masks, AVX512-style masks, and length-based controls, choosing compare/IV types and recording load/store bias.
- Cost state is split between scalar and vector `vector_costs` objects plus statement-cost vectors such as `LOOP_VINFO_SCALAR_ITERATION_COST`. Profitability thresholds and suggested unroll factors are derived from target-specific `finish_cost`.
- SLP state (`slp_tree`, `slp_instance`) drives most reduction analysis in this chunk. Reduction PHIs are linked via `slp_node_instance->reduc_phis`; SLP children are followed through `SLP_TREE_REDUC_IDX`; SLP node type is set to cycle or reduction categories for later transformation.

## Dependencies

This chunk depends heavily on GCC loop, GIMPLE, SSA, scalar-evolution, target, and vectorizer infrastructure included at the top of the file. Important external dependencies visible here include:

- Loop and CFG utilities: `get_loop_exit_edges`, `get_loop_exit_condition`, `loop_preheader_edge`, `loop_latch_edge`, `single_exit`, `flow_bb_inside_loop_p`, `flow_loop_nested_p`, dominator checks, and loop iteration estimates.
- Scalar evolution and niter analysis: `analyze_scalar_evolution`, `evolution_part_in_loop_num`, `initial_condition_in_loop_num`, `number_of_iterations_exit_assumptions`, `chrec_contains_undetermined`, `scev_reset_htab`, and `free_numbers_of_iterations_estimates`.
- Vectorizer analysis helpers defined elsewhere: `vect_find_stmt_data_reference`, `vect_analyze_data_refs`, `vect_analyze_data_ref_accesses`, `vect_mark_stmts_to_be_vectorized`, `vect_analyze_data_ref_dependences`, `vect_analyze_slp`, `vect_make_slp_decision`, `vect_optimize_slp`, `vect_gather_slp_loads`, `vect_slp_analyze_operations`, `vect_analyze_data_refs_alignment`, `vect_enhance_data_refs_alignment`, and runtime alias pruning helpers.
- Target hooks and optabs: `targetm.vectorize.autovectorize_vector_modes`, `targetm.vectorize.split_reduction`, `targetm.scalar_mode_supported_p`, `direct_internal_fn_supported_p`, `directly_supported_p`, `expand_vec_cmp_expr_p`, `can_implement_p`, `can_vec_perm_const_p`, load/store lane support checks, `get_len_load_store_mode`, and `internal_len_load_store_bias`.
- GIMPLE builders and SSA utilities: `gimple_build`, `gimple_build_assign`, `gimple_build_call_internal`, `create_phi_node`, `add_phi_arg`, `make_ssa_name`, `gsi_insert_*`, `fold_stmt`, immediate-use iterators, and operand iterators.
- Tree/type utilities: vector type builders, `truth_type_for`, `build_nonstandard_integer_type`, `build_vector_from_val`, `build_index_vector`, `TYPE_VECTOR_SUBPARTS`, `TYPE_MODE`, `VIEW_CONVERT_EXPR`, and overflow/type predicates.

## Risks And Edge Cases

- Main-exit selection for multiple-exit loops is conservative but subtle. It prefers analyzable exits dominated by later candidates and falls back for uncounted loops only when the latch predecessor has an exit. Misclassification affects niter assumptions, early-break handling, and transformation legality.
- `vect_get_loop_niters` rewrites `may_be_zero` cases into assumptions or conditional niters. It contains an explicit overflow caveat for `niter + 1` and a PR113210 repair path for folding back to an integer `niter - 1`.
- Nonlinear IV support is intentionally narrow and integer-only. It marks `LOOP_VINFO_NON_LINEAR_IV` based on the last detected PHI's evolution type, so interactions with multiple PHIs and later transformation support must be checked in later chunks.
- Partial-vector support has several mutually exclusive styles. The code disables partial vectors if mask and length controls are mixed, if no compare/IV type can be found, if target mask generation is unsupported, if signed zeros cannot be preserved for fold-left cases, or if uncounted loops have unknown upper bounds.
- AVX512-style masking requires integer-mode one-bit-element masks and may require saturating comparisons when compare precision is narrower than the IV. The cost model notes several approximations around split masks and mask-register pressure.
- Length-based partial vectors depend on matching load/store modes and a supported bias. Bias `-1` forbids multiple loop lengths to avoid zero-length operations. SELECT_VL use is restricted to single-rgroup, factor-one, non-constant or unknown-niter cases and disallowed for multi-lane SLP.
- SLP retry logic must restore many mutated fields. Missing a field in rollback can make the second analysis inconsistent; this chunk resets major SLP, alias, mask/lens, peeling, threshold, and cost state but any new state added elsewhere must be audited against this rollback.
- Profitability analysis mixes scalar-cost estimates, target vector costs, peeling costs, versioning costs, and partial-vector control costs. Several comments call out approximations and target-dependent branch-layout uncertainty.
- Reduction recognition rejects many ambiguous use patterns to preserve correctness. It is especially cautious for double reductions with multiple loop-closed PHIs, reduction values used in-loop, non-single-use operation chains, mixed min/max signedness, and negative reduction paths.
- Conditional reduction support has known limitations. The epilogue algorithm comments that one PR92772 case is broken for masked-vector architectures without `fold_extract_last`. Variable-length vector fallback for condition reductions is guarded by earlier support checks.
- Reusable accumulator logic for vectorized epilogues depends on matching main-loop scalar results, vector type divisibility, available intermediate reductions/extracts, and compatible epilogue adjustments. Incorrect reuse would corrupt reduction results when skipping or chaining epilogues.
- Fold-left reductions preserve order but have limited direct masked IFN support. Open-coded fold-left requires constant-size vectors and conditional expression support for masking.

## Unresolved Cross-Chunk References

- `vectorizable_reduction` continues in chunk `chunk_6d02e7e26b0e_0002` starting at line 7401. The remaining checks for fold-left/direct reduction support, target operation availability, reduction metadata finalization, cost modeling calls, and transformation-time behavior are not visible here.
- Many transformation helpers used by analysis in this chunk are defined later or in other vectorizer files, including `vect_transform_reduction`, loop mask/length emission, loop peeling/versioning transforms, data-reference transformation, and final loop vectorization entry points.
- The complete behavior of nonlinear IV transformation is not visible in this chunk. This chunk only recognizes and records nonlinear IV evolution.
- The final per-file narrative for `tree-vect-loop.cc` must merge this chunk with the later chunk to describe full reduction transformation, remaining vectorizable statement kinds, loop transformation, and pass integration.


### chunk_6d02e7e26b0e_0002 lines 7401-11831

# Chunk Research: chunk_6d02e7e26b0e_0002

Source path: `sources/gcc/gcc/tree-vect-loop.cc`  
Line range: 7401-11831

## Scope

This chunk covers the late analysis and transformation machinery for GCC loop vectorization. It starts in the middle of `vectorizable_reduction`, then covers reduction code generation, cycle PHI generation, LC PHIs, generic PHIs, first-order recurrences, linear and nonlinear induction PHIs, live-out extraction, partial-vector mask/length bookkeeping, profile and epilogue-vinfo updates, early-break loop adjustments, the main `vect_transform_loop` driver, masked-store sinking, and partial-vector IV wrap checks.

The slice is strongly stateful. Most functions read or mutate `loop_vec_info`, `stmt_vec_info`, `slp_tree`, `slp_instance`, `vect_reduc_info`, loop CFG edges, GIMPLE SSA names, PHI nodes, and vectorization cost vectors.

## APIs and Entry Points

- `vectorizable_reduction` tail, lines 7401-7846: validates reduction legality and cost state after earlier pattern detection. It selects epilogue reduction functions, handles fold-left/in-order reductions, checks variable-length vector constraints, chooses single def-use-cycle mode, records partial-vector requirements, sets `SLP_TREE_TYPE`, and updates representative `STMT_VINFO_DEF_TYPE`.
- `vect_emulate_mixed_dot_prod`, lines 7855-7929: emits a signed-dot-product sequence that emulates mixed signedness dot products using signed conversions, offsetting of the unsigned operand, two compensating `DOT_PROD_EXPR`s, and a final conversion to the reduction type.
- `vect_transform_reduction`, lines 7935-8285: transforms reduction backedge definitions. It handles fold-left reductions through `vectorize_fold_left_reduction`, single def-use-cycle reductions, lane-reducing reductions, conditional internal functions, masked loops, and mixed-dot-product emulation.
- `vect_transform_cycle_phi`, lines 8288-8486: creates vector PHIs for reduction/cycle PHIs and initializes them from preheader values, neutral values, reusable accumulators, nested-cycle inputs, or integer-induction conditional-reduction seeds.
- `vectorizable_lc_phi` and `vect_transform_lc_phi`, lines 8491-8553: analyze and transform loop-closed SSA PHIs by validating vector types and creating vector LC PHIs.
- `vectorizable_phi`, lines 8558-8648: analyzes or transforms generic PHIs in basic-block vectorization, with bool mask/data-type mismatch checks and cost accounting.
- `vectorizable_recurr`, lines 8700-8869: supports first-order recurrences by creating a vector recurrence PHI and `VEC_PERM_EXPR` shuffles that are later completed by SCC scheduling.
- `vect_emulated_vector_p`, `vect_can_vectorize_without_simd_p`, lines 8875-8911: identify vector types that need scalar/integer-mode lowering and the limited operation set that can be handled without SIMD support.
- Nonlinear induction helpers, lines 8915-9183: build initial vectors, peel initial values, compute vector steps, and update vector IVs for shift, negate, and multiply induction evolutions.
- `vectorizable_nonlinear_induction`, lines 9194-9501: validates and transforms nonlinear induction PHIs. It currently excludes nested nonlinear induction, multi-lane SLP nonlinear induction, non-integral types, variable-length multiply induction, unsupported shift ranges, and unsupported target operations.
- `vectorizable_induction`, lines 9505-10027: validates and transforms normal additive induction PHIs, including nested-loop restrictions, floating-point induction gating, bit-precision rejection, variable-length vector handling, SLP group IV construction, peeling adjustment, `.SELECT_VL` length-sensitive updates, and IV reuse across copies.
- `vectorizable_live_operation_1` and `vectorizable_live_operation`, lines 10034-10474: create scalar live-out values from vector definitions, including reduction epilogues, lane extraction, masked/length-based extract-last handling, loop-closed SSA repair, early-break exits, and BB-SLP replacement.
- Partial-vector helpers, lines 10481-10828: `loop_niters_no_overflow`, mask type resizing, mask/length recording and extraction, and generation of a length mask through `IFN_VCOND_MASK_LEN`.
- `scale_profile_for_vect_loop`, lines 10836-10879: rescales loop profile counts and exit probabilities after vectorization.
- `update_epilogue_loop_vinfo`, lines 10898-10975: retargets copied epilogue-loop `loop_vec_info` statements and data references, then advances data-reference inits.
- Early-break helpers, lines 10987-11151: move pre-break stores and update virtual uses, plus generate a scalar IV/count variable for early-break merge semantics.
- `vect_transform_loop`, lines 11161-11554: the main vectorization transform driver. It performs versioning, peeling, discriminator/profile updates, loop-niter setup, early-break motion, SLP scheduling, loop-invariant emission, stale scalar IFN cleanup, loop condition replacement, loop-bound/profile rescaling, SLP cleanup, and epilogue-vinfo update.
- `optimize_mask_stores`, lines 11580-11766: creates semi-hammock CFG blocks to skip groups of masked stores when the vector mask is all zero, moving producer statements into the store block when safe.
- `vect_iv_limit_for_partial_vectors` and `vect_rgroup_iv_might_wrap_p`, lines 11775-11831: compute a conservative IV limit for partial-vector mask/length rgroups and test whether the compare IV might wrap before reaching an all-false/all-zero control state.

## Control Flow

Reduction analysis in this chunk begins by normalizing a conditional reduction code back to its underlying tree code when possible, then tests whether reassociation is legal. If reassociation is not legal but fold-left is required, the code narrows support to non-chain or single-element reduction chains and supported tree or conditional internal operations. It rejects multiple-copy condition reductions, chooses target-supported reduction internal functions, and records special mask-vector fallback vector types when boolean vector reductions need a data-vector representation.

The reduction path then adds stricter rules for variable-length vectors: unsupported target epilogue reductions fail unless extract-last semantics apply; double reductions or neutral-value SLP initialization may require `IFN_VEC_SHL_INSERT`; unchained SLP reductions require duplicate-and-interleave support and vector element counts that are multiples of the SLP group size. Conditional reductions additionally require a known maximum loop iteration count that fits in the generated index type. If the reduction can be collapsed into a single def-use cycle, target support for the loop operation is checked, with a limited word-mode fallback for emulated vector operations.

`vect_transform_reduction` uses the `vect_reduc_info` decisions made during analysis. Fold-left reductions immediately dispatch to `vectorize_fold_left_reduction`. Other reductions must be single-def-use-cycle or lane-reducing reductions. The function collects vector operands, handles conditional internal function conventions, pads or reorders lane-reducing operand vectors to distribute effective operations across accumulator cycles, and then emits either copies, masked conditional calls, explicit conditional expressions, mixed-dot-product emulation, internal calls, or normal vector assignments. Generated statements are pushed into the SLP node's vector definitions, except single-def-use cycles feed subsequent copies through the reduction operand vector.

Cycle PHI transformation first skips scalar PHIs for extract-last and fold-left reductions. Otherwise it determines the number of vector PHIs, possibly forcing one PHI for single-cycle reductions, then computes initial vector definitions. Special cases include integer-induction conditional reductions, nested cycles, reduction chains, neutral-value epilogue adjustment, and reusable accumulators from a prior main loop. If a reusable accumulator has a different type or width, the code builds partial reduction/conversion statements and inserts them near the main-loop or skip edge before creating the new reduction PHIs.

The recurrence and induction flows are separate from reductions. First-order recurrence analysis verifies that the recurrence distance fits within half a vector and that initialization is possible for variable-length vectors. Transform mode creates the initial vector, a recurrence PHI, and one `VEC_PERM_EXPR` per copy, leaving backedge operands to be patched later by SCC scheduling. Additive induction transformation reconstructs scalar steps from SCEV data, builds one or more vector IVs for SLP groups, adjusts starts for masked peeling, emits PHI/update cycles at the standard IV increment position, handles variable-length or `.SELECT_VL` updates, and reuses earlier IVs for additional copies. Nonlinear induction uses a narrower path for negation, shifts, and multiplication and rejects several cases before constructing init, step, PHI, and update statements.

Live-out handling has a two-phase shape. During analysis (`vec_stmt_p == false`) it records live SLP lanes, disables partial-vector use when unsupported, or records a loop mask/length needed for extract-last. During transformation it either delegates reductions to `vect_create_epilog_for_reduction` or extracts scalar lanes from vector definitions. Loop vectorization repairs LC-SSA at exit blocks by replacing scalar exit PHIs with scalar assignments built from vector PHIs. Basic-block SLP inserts extraction near the vector definition and rewrites uses only when dominance and loop-boundary constraints are satisfied.

`vect_transform_loop` orchestrates the final CFG and IR rewrite. It optionally splits exit edges, versions the loop, computes/records niters, peels for alignment/epilogue/profitability, assigns discriminators, computes vector loop niters, prepares masked peels, moves early-break statements, removes scalar clobbers and prefetches, schedules SLP, emits invariant pattern statements, stubs out scalar internal functions that should not survive, sets the vector loop condition, rescales loop bounds and profile counts, frees SLP instances, clears `safelen`, and updates an epilogue loop if one was created.

`optimize_mask_stores` is a post-vectorization CFG cleanup. It scans loop bodies for `IFN_MASK_STORE`, then for each store creates a branch that skips a new store block when the mask is zero. It rewrites memory SSA through a new PHI in the join block and opportunistically moves preceding vector producer statements into the store block, stopping on memory writes, volatile ops, non-SSA LHSs, external uses, or incompatible VUSEs.

## State and Data Structures

Important mutable state includes:

- `VECT_REDUC_INFO_*`: reduction code, type, target reduction function, neutral op, mask fallback vector type, forced single-cycle mode, result position for lane-reducing distribution, initial values, induction conditional initial value, epilogue adjustment, reused accumulator, and partial-vector usage.
- `SLP_TREE_*`: vector type, lanes, children, scalar statements, reduction index, live lanes, vector definitions, representative statements, and tree type (`cycle_phi_info_type`, `lc_phi_info_type`, `phi_info_type`, `recurr_info_type`, `induc_vec_info_type`).
- `STMT_VINFO_*`: definition type transitions between `vect_internal_def`, `vect_reduction_def`, `vect_double_reduction_def`, `vect_induction_def`, and `vect_first_order_recurrence`; relevance/liveness; related statements for copied epilogue loops; loop PHI evolution metadata.
- `LOOP_VINFO_*`: vector factor, masks, lengths, partial-vector style, main exit, scalar loop copy, early-break state, peeling fields, niters, data-reference advancement, invariant pattern sequences, SLP instances, and loop mode.
- CFG/SSA state: newly created PHIs, GIMPLE assignments/calls/conditions, SSA names, virtual operands (`VUSE`/`VDEF`), immediate-use rewriting, block counts, edge probabilities, loop bounds, and dominator information.

The chunk relies on GCC's `poly_uint64`/`poly_int64` machinery for fixed and variable-length vectors. Many transformations split paths based on `nunits.is_constant ()`, partial-vector style, or whether lengths/masks are available.

## Dependencies

This chunk depends heavily on APIs and analysis performed earlier in the file and elsewhere in GCC:

- Earlier reduction helpers: `fold_left_reduction_fn`, `reduction_fn_for_scalar_code`, `sbool_reduction_fn_for_fn`, `neutral_op_for_reduction`, `needs_fold_left_reduction_p`, `vect_model_reduction_cost`, `get_initial_defs_for_reduction`, `info_for_reduction`, `vect_find_reusable_accumulator`, `vect_create_partial_epilog`, `vect_create_epilog_for_reduction`, `merge_with_identity`, `vectorize_fold_left_reduction`, `use_mask_by_cond_expr_p`, `build_vect_cond_expr`, `vect_reduction_update_partial_vector_usage`, and lane-reducing analysis.
- Vector def and SLP scheduling helpers: `vect_get_vec_defs`, `vect_get_slp_defs`, `vect_get_slp_vect_def`, `vect_get_num_copies`, `vect_schedule_slp`, `vect_finish_stmt_generation`, `vect_init_vector`, `vect_get_new_vect_var`, and `vect_create_destination_var`.
- Loop and peeling helpers: `vect_build_loop_niters`, `vect_do_peeling`, `vect_gen_vector_loop_niters`, `vect_use_loop_mask_for_alignment_p`, `vect_prepare_for_masked_peels`, `vect_set_loop_condition`, `vect_vf_for_cost`, `vect_max_vf`, and data-reference update helpers.
- Target capability checks: `direct_internal_fn_supported_p`, `directly_supported_p`, `target_supports_op_p`, `can_vec_perm_const_p`, `can_vec_extract_var_idx_p`, `can_float_p`, `expand_vec_cond_expr_p`, and internal function selectors.
- GCC IR/CFG utilities: GIMPLE builders, SSA-name builders, PHI creation/removal, immediate-use iteration, edge splitting, basic-block creation, dominator updates, profile scaling, loop bound utilities, `wi`/`widest_int`, and GMP-backed exponentiation for nonlinear multiply peeling.

## Risks and Edge Cases

- The chunk contains many legality gates that prevent wrong-code for reassociation-sensitive reductions, fold-left reductions, double reductions, variable-length vector initialization, condition reductions, and unsupported target reduction functions. Any missed gate here can change scalar semantics.
- Boolean vector reductions are delicate. The code may need to switch from mask-vector representation to same-sized boolean data vectors, and failures are reported as missed vectorization rather than ICEs.
- Lane-reducing reductions carry def/use-width mismatches. The operand padding and result-position rotation are designed to avoid broken reduction chains and improve ILP; off-by-one errors in `effec_ncopies`, `effec_reduc_ncopies`, or result rotation would miswire SLP definitions.
- Reused accumulators across main/epilogue loops require type conversion, partial reduction, insertion-point selection, and state mutation on `accumulator->reduc_input`. Incorrect placement can disturb loop bookkeeping or skip-edge semantics.
- First-order recurrence support explicitly leaves backedge operands unresolved until `vect_schedule_scc`; this is a cross-phase dependency and a likely source of invalid temporary operands if scheduling assumptions change.
- Nonlinear induction has multiple semantic traps: shift amounts must avoid undefined behavior, multiply induction uses unsigned arithmetic and modular exponentiation, early-break multiply peeling is asserted away, and variable-length multiply induction is not supported.
- Additive induction in variable-length and `.SELECT_VL` loops depends on length controls that may vary between iterations. The update path must use `vect_get_loop_len` rather than a constant VF when select-VL is active.
- Live-out extraction for early exits intentionally extracts the first element for non-main exits or vector-peeled early breaks because scalar execution restarts that iteration. This is tightly coupled to early-break CFG semantics.
- `optimize_mask_stores` rewrites CFG and memory SSA. It assumes same-mask stores are adjacent in the reverse worklist traversal and only sinks producers with local uses and compatible VUSEs. Incorrect producer motion would break memory ordering or dominance.
- Profile scaling in `scale_profile_for_vect_loop` compensates for flat/unreliable profiles, but comments and heuristics indicate this is approximate. Bad scaling can affect later optimization decisions.
- `vect_rgroup_iv_might_wrap_p` is conservative when maximum loop iterations are unknown. This may reject profitable partial-vector forms but protects against wraparound before masks/lengths become all false/zero.

## Unresolved Cross-Chunk References

- The beginning of `vectorizable_reduction` is outside this chunk. The origins of `reduc_info`, `reduc_chain`, `double_reduc`, `lane_reducing`, `slp_op`, `vectype_in/out`, `op`, and reduction-type classification need earlier-chunk context.
- Reduction epilogue generation is mostly outside this chunk. `vect_create_epilog_for_reduction`, `vect_create_partial_epilog`, and fold-left expansion determine how the state recorded here becomes scalar results.
- Mask and length rgroups are recorded and consumed here, but their full initialization and final control generation are in earlier/later code around partial-vector analysis and loop condition setup.
- SLP scheduling completes several placeholders created here, especially recurrence permute operands and reduction PHI latch arguments.
- `vect_transform_loop` calls many major helpers whose implementations are outside this line range, including loop versioning, peeling, vector niter generation, masked peel preparation, loop condition setting, and data-reference advancement.
- The next chunk is needed to see consumers of `vect_iv_limit_for_partial_vectors` and `vect_rgroup_iv_might_wrap_p` if any later partial-vector analysis or transformation relies on them after line 11831.

