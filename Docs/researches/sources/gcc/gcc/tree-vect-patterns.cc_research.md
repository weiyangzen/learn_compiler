# Research: sources/gcc/gcc/tree-vect-patterns.cc

## Purpose

`tree-vect-patterns.cc` is GCC's tree-vectorizer pattern-recognition stage for scalar GIMPLE. It analyzes already-identified vectorizable statements, infers narrower precisions and boolean mask widths, recognizes scalar idioms that map better to vector operations, and records replacement pattern statements for later vector transformation rather than mutating the original IR immediately. The top-level entry point is `vect_pattern_recog`, which first runs precision inference and then scans each vectorizable statement through an ordered recognizer table (`vect_determine_precisions` at lines 7377-7428, recognizer table at 7441-7480, dispatcher at 7773-7805).

## Important APIs and Data Structures

### Core vectorizer state

- `vec_info` and `stmt_vec_info` are the central analysis records. This file relies on `vinfo->lookup_stmt`, `vinfo->lookup_def`, `vinfo->add_stmt`, `vinfo->move_dr`, and many `STMT_VINFO_*` fields to attach pattern metadata, vector types, mask precision, reduction indices, and def-kind state.
- `loop_vec_info` gates loop-only transforms such as reductions, gather/scatter, conditional stores, preheader insertion for external defs, and iterative mask-precision solving.
- `gimple`, `gassign`, `gcall`, `gcond`, and `gphi` are the IR node classes pattern matching operates on.

### Pattern bookkeeping helpers

- `vect_init_pattern_stmt`, `vect_set_pattern_stmt`, `append_pattern_def_seq`, and `append_inv_pattern_def_seq` build the deferred replacement representation and keep `related_stmt`, `pattern_stmt_p`, `vectype`, and mask metadata coherent (lines 120-192).
- `vect_mark_pattern_stmts` finalizes the relationship between an original scalar statement and its synthesized pattern sequence, including nested-pattern replacement and reduction-index transfer (lines 7484-7635).
- `vect_pattern_recog_1` enforces "first match wins" while still allowing later recognizers to inspect statements already moved into a pattern definition sequence (lines 7655-7693).

### Precision and range analysis

- `vect_get_range_info` wraps GCC range-query infrastructure and intersects value ranges with known nonzero bits before narrowing decisions (lines 68-104).
- `vect_determine_min_output_precision`, `vect_determine_precisions_from_range`, and `vect_determine_precisions_from_users` compute `min_output_precision`, `min_input_precision`, `operation_precision`, and `operation_sign` for later narrowing/over-widening transforms (lines 6911-7160).
- `vect_determine_mask_precision` iteratively computes boolean mask element widths, selecting either true mask vectors or normal vectors depending on consumer/producer shape (lines 7213-7353).

### Operand normalization

- `vect_unpromoted_value` records an operand after stripping casts plus the def-kind and optional casting statement that produced it.
- `vect_look_through_possible_promotion` peels sign changes and integer promotions while preserving whether the chain remains vectorizable and whether uses stay single-use.
- `vect_widened_op_tree` recognizes recursive trees of widened arithmetic, shift, and mixed-sign inputs and is a foundational matcher for widening idioms such as dot product, SAD, widen-plus/minus, average, and mul-high (lines 562-692).
- `vect_convert_input`, `vect_convert_inputs`, `vect_convert_output`, and `vect_split_statement` materialize or reuse conversion points so a matched pattern can be expressed in the scalar types required by the eventual vector instruction (lines 708-996).

### Pattern builders and capability checks

- `vect_supportable_direct_optab_p`, `vect_supportable_conv_optab_p`, `target_has_vecop_for_code`, and `supportable_widening_operation` queries are used throughout to reject patterns the target backend cannot lower.
- `vect_gimple_build` abstracts over building either a normal assignment or an internal-function call from a `code_helper` (lines 7809-7822).

### Recognizer families

The recognizer table spans several categories:

- Widening/reduction idioms: `vect_recog_dot_prod_pattern`, `vect_recog_sad_pattern`, `vect_recog_widen_sum_pattern`, `vect_recog_widen_mult_pattern`, `vect_recog_widen_plus_pattern`, `vect_recog_widen_minus_pattern`, `vect_recog_widen_abd_pattern`.
- Narrowing/precision idioms: `vect_recog_over_widening_pattern`, `vect_recog_mulhs_pattern`, `vect_recog_average_pattern`, `vect_recog_cast_forwprop_pattern`.
- Scalar emulation and builtin lowering: `vect_recog_pow_pattern`, `vect_recog_popcount_clz_ctz_ffs_pattern`, `vect_recog_ctz_ffs_pattern`, `vect_recog_mult_pattern`, division/modulo helpers.
- Saturating arithmetic: `vect_recog_sat_add_pattern`, `vect_recog_sat_sub_pattern`, `vect_recog_sat_trunc_pattern`.
- Boolean/mask/memory idioms: `vect_recog_gcond_pattern`, `vect_recog_bool_pattern`, `vect_recog_mask_conversion_pattern`, `vect_recog_gather_scatter_pattern`, `vect_recog_cond_store_pattern`.
- Bitfield and shift/rotate idioms: `vect_recog_bitfield_ref_pattern`, `vect_recog_bit_insert_pattern`, `vect_recog_rotate_pattern`, `vect_recog_vector_vector_shift_pattern`.

## Control Flow

### 1. Pre-pass: derive useful widths and mask forms

`vect_pattern_recog` begins by calling `vect_determine_precisions` (line 7779). That routine:

- Iterates to a fixed point over boolean statements in loop vectorization to determine `mask_precision`, because PHIs and boolean chains can feed each other (lines 7385-7410).
- Walks basic blocks in reverse order to propagate required result widths from users backward (`vect_determine_min_output_precision`, `vect_determine_precisions_from_users`) and combine them with forward range facts from SSA ranges (`vect_determine_precisions_from_range`) (lines 7412-7426, 6911-7160).

This pre-pass is what enables later pattern recognizers like `vect_recog_over_widening_pattern`, `vect_recog_average_pattern`, and `vect_recog_abd_pattern` to know whether extra upper bits are semantically dead and whether narrowing is legal.

### 2. Main scan: ordered recognizer dispatch

After precision setup, `vect_pattern_recog` scans each vectorizable GIMPLE statement in block order and runs every recognizer in the static table (lines 7783-7799). Ordering is explicit and semantically important: more specific or enabling transforms must run before more general ones, e.g. over-widening before average, dot-product/SAD before widen-sum, gather/scatter before mask conversion (lines 7438-7479).

Each recognizer returns either:

- `NULL`, meaning no safe or profitable pattern match, or
- a synthesized final statement plus any prerequisite statements accumulated in `STMT_VINFO_PATTERN_DEF_SEQ`.

`vect_pattern_recog_1` then records the result via `vect_mark_pattern_stmts`, which ties the original statement to the new pattern statement without changing the CFG or normal statement stream yet.

### 3. Pattern construction model

This file does not directly replace the original scalar statement in the live GIMPLE sequence. Instead it:

- Creates temporary SSA names with `vect_recog_temp_ssa_var`.
- Stores earlier helper statements in `STMT_VINFO_PATTERN_DEF_SEQ`.
- Marks the original scalar statement as `in_pattern_p`.
- Creates a synthetic "main" pattern statement linked bidirectionally through `STMT_VINFO_RELATED_STMT`.

This deferred model lets later vectorization stages consume the synthetic vectorizable expression while original scalar statements remain available for other scalar uses and for analysis consistency.

### 4. Typical recognizer shape

Most recognizers follow a common internal flow:

1. Confirm the root statement shape and relevant def-use chain.
2. Normalize operands by peeling promotions, sign changes, or prior pattern nodes.
3. Query target support for the vector operation or internal function.
4. Emit conversion helpers into the pattern definition sequence if needed.
5. Build the final GIMPLE assignment or internal call representing the vector-friendly idiom.

Examples:

- `vect_recog_dot_prod_pattern` traces a reduction add back into a widened multiply tree, checks mixed-sign handling, converts inputs to a common half type, and emits `DOT_PROD_EXPR`.
- `vect_recog_bool_pattern` rewrites scalar bool chains into integer/mask-friendly forms that vector lowering can represent consistently across lane widths (lines 6001-6244).
- `vect_recog_gather_scatter_pattern` converts already-classified gather/scatter DRs into internal calls, including mask normalization and offset conversion (around lines 6507 onward in the source).

## Dependencies

### GCC middle-end infrastructure

- SSA and GIMPLE APIs: `gimple_build_assign`, `gimple_build_call_internal`, `make_temp_ssa_name`, iterators, `SSA_NAME_DEF_STMT`, use iterators.
- Vectorizer metadata and utilities from `tree-vectorizer.h`, including vector type selection, reduction classification, data-reference metadata, mask-type selection, and backend capability hooks.
- Range analysis through `get_range_query (cfun)` and wide-int helpers.
- Backend lowering capability checks through optabs, `insn_data`, `direct_internal_fn_supported_p`, `can_implement_p`, and target hooks.
- Data-reference and alias helpers for gather/scatter and conditional store transformations.

### Direct file-level include dependencies

The include list shows this file sits at the intersection of GIMPLE IR, vectorizer analysis, backend instruction capability modeling, alias/range analysis, and builtins/internal functions. Notable dependencies include:

- `tree-vectorizer.h`
- `internal-fn.h` and `case-cfn-macros.h`
- `optabs-tree.h`, `insn-config.h`, `recog.h`
- `gimple-range.h`
- `tree-vector-builder.h`
- `vec-perm-indices.h`
- `alias.h`

## Integration Points

### Upstream inputs

- Consumes only statements already marked vectorizable in `stmt_vec_info`.
- Relies on prior loop/data-reference analysis for `STMT_VINFO_DATA_REF`, gather/scatter classification, reduction identification, and vector mode selection.
- Relies on prior SSA range propagation for narrowing profitability and legality.

### Downstream consumers

- Later vectorization stages use `STMT_VINFO_RELATED_STMT`, `STMT_VINFO_PATTERN_DEF_SEQ`, `pattern_stmt_p`, `mask_precision`, and `STMT_VINFO_VECTYPE` to transform the synthetic pattern instead of the original scalar statement.
- DCE can eventually remove superseded scalar statements once vector transformation rewires uses, as documented in the `vect_pattern_recog` commentary (lines 7696-7805).
- Target-specific lowering depends on this file choosing only patterns expressible through available vector optabs or internal functions.

### Cross-cutting integration behavior

- `vect_get_external_def_edge` allows some conversion helpers to be hoisted to a loop preheader edge rather than embedded in the pattern, which changes where scalar support code is materialized (lines 201-210 onward and 937-945).
- `append_inv_pattern_def_seq` is specifically for invariant scalar helper code that should live in the loop preheader, not be vectorized.
- Boolean/mask handling integrates with both statement vectorization and masked memory builtins, so `vect_recog_bool_pattern`, `vect_recog_gcond_pattern`, `vect_recog_gather_scatter_pattern`, and `vect_recog_mask_conversion_pattern` must agree on mask width conventions.

## Risks

### Ordering sensitivity

Recognizer order is part of correctness and profitability. The table comment explicitly notes that the first match wins, so moving entries can silently change emitted patterns, disable enabling rewrites, or select a less precise transform first (lines 7438-7479).

### Metadata consistency is fragile

This file mutates analysis metadata heavily without immediately rewriting the main statement stream. Bugs in `STMT_VINFO_RELATED_STMT`, reduction-index transfer, or def-sequence insertion order can miscompile later vector transformation even if the local pattern itself looks valid.

### Target-support mismatches

Many recognizers depend on exact backend support checks. Missing one check, using the wrong optab subtype, or mishandling mixed-sign widening can produce synthetic patterns that cannot be lowered on some targets.

### Precision narrowing safety

The narrowing logic combines range facts, user-driven required precision, and operator-specific truncatability rules. Incorrect assumptions around signed overflow, shift ranges, boolean lane widths, or undefined behavior could make over-widening and average/mul-high rewrites unsound.

### Nested pattern interactions

`vect_split_statement` and `vect_mark_pattern_stmts` support replacing statements inside existing pattern definition sequences. That is powerful but high-risk: nested edits can easily break statement ordering, stale SSA references, or reduction path tracking if a later recognizer partially rewrites an earlier pattern.

### Loop-only and CFG-sensitive transforms

Several transforms assume loop vectorization, stable preheaders, or early-break structure. Applying them outside those conditions would be invalid; the current code has explicit guards, so future edits need to preserve those guards.

### Boolean mask representation complexity

The file supports both "normal vectors of integers representing booleans" and target mask vectors. Conversions across differing lane counts or widths are subtle, especially for conditional memory operations and bool PHIs. This area is particularly integration-sensitive.

## Test/Build Signals

### Built-in diagnostics and debug signals

- Pattern detection emits vectorizer dump notes through `vect_pattern_detected`.
- Range and narrowing decisions emit explanatory dump output in `vect_get_range_info`, `vect_determine_precisions_from_range`, `vect_determine_precisions_from_users`, and `vect_determine_mask_precision`.
- `DUMP_VECT_SCOPE` scopes both `vect_determine_precisions` and `vect_pattern_recog`, so vectorizer dumps are the primary runtime signal for validating this file's behavior.

### Assertions and defensive checks

- There are frequent `gcc_assert` checks around vectype/mask consistency, statement ownership, and pattern replacement invariants.
- Many recognizers fail closed when target support, SSA form, or type conditions are not exact, which reduces silent mis-lowering risk but increases dependence on broad tests for profitability regressions.

### Build and regression expectations

Because this file is part of GCC's middle-end vectorizer, meaningful validation requires:

- Building the compiler successfully after changes to confirm IR/API compatibility.
- Running vectorizer-focused tests that exercise reductions, widening/narrowing idioms, boolean masks, masked loads/stores, saturating arithmetic, and target-specific optab availability.
- Inspecting vectorizer dump output to confirm that recognizers fire in the expected order and emit the intended pattern statements.

Within this single-file analysis, the strongest signals are the explicit target-capability guards plus the extensive dump instrumentation, both of which indicate this code is expected to be validated through GCC testsuite coverage and vectorizer dump inspection rather than local unit tests.
