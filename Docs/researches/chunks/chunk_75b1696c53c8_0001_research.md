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
