# Chunk Research: chunk_aa8ddf51ebe6_0003

Source path: `sources/gcc/gcc/config/aarch64/aarch64.cc`
Line range: 16848-24939

## Scope

This chunk starts at the end of AArch64 builtin gimple folding and continues through builtin expansion, approximate floating-point expansion helpers, scheduler hooks, the AArch64 vectorizer cost model, target option override and per-function target attribute handling, function multiversioning support, inlining compatibility checks, TLS/symbol classification, varargs ABI support, AAPCS64 HFA/HVA classification, vector-mode selection, type mangling/conversion hooks, Cortex-A53 erratum prescan logic, and SIMD/SVE immediate predicates. The chunk ends inside `aarch64_mask_from_zextract_ops`; that function continues outside the requested range.

## APIs and Entry Points

- Builtin hooks and helpers:
  - tail of builtin gimple folding, lines 16848-16860.
  - `aarch64_expand_builtin`, lines 16864-16879, implements `TARGET_EXPAND_BUILTIN`.
  - `aarch64_builtin_decl`, lines 16882-16895, implements `TARGET_BUILTIN_DECL`.
  - `use_rsqrt_p`, lines 16900-16908, gates approximate reciprocal square-root use.
  - `aarch64_builtin_reciprocal`, lines 16913-16931, returns replacement rsqrt builtins for eligible general builtins.
  - `aarch64_emit_mult`, `aarch64_emit_approx_sqrt`, `aarch64_emit_approx_div`, and `aarch64_emit_opt_vec_rotate`, lines 16941-17172.
- Scheduler hooks:
  - `aarch64_sched_issue_rate`, lines 17175-17179.
  - `aarch64_sched_variable_issue`, lines 17182-17196.
  - `aarch64_sched_first_cycle_multipass_dfa_lookahead`, lines 17198-17204.
  - `aarch64_first_cycle_multipass_dfa_lookahead_guard`, lines 17211-17216.
- Vectorizer cost model:
  - `aarch64_vector_load_decl` and `aarch64_accesses_vector_load_decl_p`, lines 17223-17246.
  - `aarch64_vec_op_count`, lines 17251-17442, records issue-resource counts and cycle estimates.
  - `aarch64_vector_costs`, lines 17445-17579, extends `vector_costs`.
  - `aarch64_vectorize_create_costs`, lines 17600-17604.
  - cost helpers from `aarch64_builtin_vectorization_cost` through `aarch64_external_adjust_stmt_cost`, lines 17712-18748.
  - `aarch64_vector_costs::add_stmt_cost`, lines 18750-18945.
  - loop-cost adjustment, unroll-factor, finish, and loop comparison methods, lines 18950-19415.
- Tuning and target option handling:
  - `aarch64_parse_one_option_token`, `aarch64_parse_boolean_options`, `aarch64_parse_fuse_string`, `aarch64_parse_tune_string`, `aarch64_parse_sve_width_string`, and `aarch64_parse_one_override_token`, lines 19423-19588.
  - `initialize_aarch64_tls_size`, lines 19592-19622.
  - CPU/arch lookup and override parsing helpers, lines 19626-19691.
  - `aarch64_override_options_after_change_1`, lines 19693-19739.
  - `aarch64_override_options_internal`, lines 19748-20004.
  - SLS mitigation and branch-protection helpers, lines 20006-20170.
  - `aarch64_override_options`, lines 20180-20319.
  - `aarch64_override_options_after_change`, `aarch64_offload_options`, `aarch64_init_machine_status`, `aarch64_init_expanders`, `initialize_aarch64_code_model`, `aarch64_option_restore`, and `aarch64_option_print`, lines 20323-20393.
- Per-function target options and attributes:
  - `aarch64_reset_previous_fndecl`, `aarch64_save_restore_target_globals`, `aarch64_fndecl_options`, and `aarch64_set_current_function`, lines 20397-20509.
  - target attribute descriptors and handlers, lines 20514-20741.
  - `aarch64_process_one_target_attr`, `num_occurences_in_str`, and `aarch64_process_target_attr`, lines 20746-20975.
  - `aarch64_option_valid_attribute_p`, lines 20982-21075.
- Function multiversioning:
  - FMV feature data setup and `aarch64_parse_fmv_features`, lines 21077-21229.
  - `aarch64_process_target_version_attr` and `aarch64_option_valid_version_attribute_p`, lines 21234-21341.
  - priority/mask helpers, lines 21347-21429.
  - IFUNC argument type, name mangling, resolver construction, conditional dispatch blocks, dispatcher generation, dispatcher lookup, and version equivalence, lines 21444-21967.
- Inlining and IPA target information:
  - `aarch64_function_attribute_inlinable_p`, lines 21972-21979.
  - `aarch64_tribools_ok_for_inlining_p`, lines 21985-22000.
  - `aarch64_need_ipa_fn_target_info`, `aarch64_update_ipa_fn_target_info`, and `aarch64_can_inline_p`, lines 22016-22198.
- Addressing, TLS, constants, and varargs:
  - `aarch64_tlsdesc_abi_id`, lines 22203-22218.
  - symbol/TLS/address classification helpers, lines 22222-22454.
  - `aarch64_load_tp`, lines 22456-22467.
  - builtin `va_list` construction and `va_start` expansion, lines 22469-22677.
  - `aarch64_gimplify_va_arg_expr`, lines 22681-22974, under `#if TARGET_AARCH64_MS_ABI == 0`.
  - `aarch64_setup_incoming_varargs`, lines 22978-23076.
  - `aarch64_conditional_register_usage`, lines 23078-23125.
- ABI classification and vector modes:
  - `aarch64_member_type_forces_blk`, lines 23129-23149.
  - PSABI warning flags and `aapcs_vfp_sub_candidate`, lines 23164-23401.
  - `aarch64_short_vector_p`, `aarch64_composite_type_p`, and `aarch64_vfp_is_call_or_return_candidate`, lines 23408-23590.
  - `aarch64_struct_value_rtx`, vector-mode support hooks, SVE/Advanced SIMD mode helpers, preferred/autovec mode selection, lines 23594-23858.
- Type and final instruction hooks:
  - `aarch64_convert_to_type`, `aarch64_mangle_type`, `aarch64_invalid_conversion`, and `aarch64_verify_type_context`, lines 23862-23950.
  - `aarch64_prev_real_insn`, `is_madd_op`, `dep_between_memop_and_curr`, `aarch64_madd_needs_nop`, and `aarch64_final_prescan_insn`, lines 23955-24069.
- SIMD/SVE immediate and output helpers:
  - SVE index, arithmetic, saturating arithmetic, bitmask, dup, compare, and float-immediate predicates, lines 24075-24253.
  - Advanced SIMD and SVE move-immediate encoders, lines 24258-24425 and 24553-24720.
  - SVE predicate immediate helpers and FP constant representability, lines 24406-24551.
  - `aarch64_expand_maskloadstore`, `aarch64_simd_valid_mov_imm`, `aarch64_const_vec_fmov_p`, `aarch64_output_simd_mov_imm_low`, ORR/AND/XOR predicates, shift predicates, and SVE predicate validity, lines 24727-24930.
  - start of `aarch64_mask_from_zextract_ops`, lines 24936-24939.

## Control Flow

Builtin dispatch is class-based. Both expansion and declaration lookup extract `DECL_MD_FUNCTION_CODE`, split the high subcode from the low builtin class, then route general builtins to `aarch64_general_*` helpers and SVE builtins to `aarch64_sve::*`. Unsupported classes are treated as unreachable.

Approximate FP expansion is flag and mode gated. `use_rsqrt_p` requires unsafe math and no trapping math, plus either tuning support or low-precision reciprocal-sqrt flags. `aarch64_emit_approx_sqrt` rejects half precision, non-finite/trapping/size-optimized cases for sqrt, builds an all-true predicate for SVE modes, emits `rsqrte`, iterates Newton refinement with `rsqrts`, and handles zero inputs specially for non-reciprocal sqrt to avoid `Inf * 0 -> NaN`. `aarch64_emit_approx_div` follows the same pattern with `frecpe`/`frecps`, optional precision reduction, and a final multiply by the numerator when the numerator is not `1.0`.

Vector rotate expansion first prefers half-element rotates as vector permutes, then uses `XAR` when SHA3/SVE2 support and mode size allow it, then falls back to byte-amount vector permutes. The function asserts it runs before reload because it creates pseudos.

The vectorizer cost model is built around two layers. `aarch64_vec_op_count` stores abstract issue counts, then derives minimum cycles from load/store throughput, general op throughput, predicate throughput, reduction latency, and special rename pressure for selected Neoverse SVE issue models. `aarch64_vector_costs` records per-statement costs, adjusts them based on statement semantics, accumulates issue counts for loop bodies, and makes final adjustments once scalar and vector costs are both known.

`add_stmt_cost` is the main cost-model control point. It lazily analyzes loop info, detects inner-loop scalar duplication, updates the STP-sequence heuristic, refines the target-independent cost kind using scalar/vector subtype checks, adds SVE gather/scatter initialization cost, performs SVE-specific load/store and conversion adjustments, special-cases promote/demote sequences, accounts for embedded comparisons and multiply-add/boolean fusions, counts issue operations, zero-costs stores that feed same-function `vld1` loads, applies external-def vector-construction transfer costs, and records the final ceiling cost.

Loop finish/comparison logic is multi-stage. `finish_cost` adds SVE WHILE predicate costs for fully masked loops, calls `adjust_body_cost`, computes a suggested unroll factor, adds gather/scatter prologue costs, and applies SLP STP-sequence and `vld1` initialization heuristics. `adjust_body_cost` compares scalar and vector issue estimates, caps VF for known short loops, penalizes predicate-limited or duplicate-lane SVE cases, uses pure latency for very low trip counts, scales costs when scalar issue looks faster, and can reduce reduction-heavy vector costs when vector reduction latency is clearly lower. `better_main_loop_than_p` can prefer an unrollable Advanced SIMD loop over SVE and otherwise compares weighted cycle estimates across any subtuning entries.

Target option override first selects CPU, arch, tune, and feature flags, then normalizes global tuning state. `aarch64_override_options` parses `-mcpu`, `-march`, `-mtune`, SLS, and branch-protection strings, resolves defaults and conflicts, computes `selected_arch`/`selected_tune`, sets assembler ISA flags, validates ABI/toolchain combinations, computes `aarch64_sve_vg`, disables shrink wrapping for speculation tracking, then delegates to `aarch64_override_options_internal`. The internal override copies tune parameters, applies generic tuning adjustments, parses `-moverride`, optionally loads user JSON tuning once, validates stack protector and sanitizer combinations, enforces SME state dependencies, initializes code/TLS models, applies prefetch/cache/scheduler/vectorization parameters via `SET_OPTION_IF_UNSET`, and finishes with repeatable post-change alignment/frame-pointer updates.

Target attributes mutate the same global option space temporarily. Attribute validation saves current target options, restores existing function or pragma target options, processes comma-separated attributes, reapplies a `target_version` attribute after `target` attributes when both are present, calls the override machinery to rebuild dependent state, stores a new target option node on the function, then restores the original global options. Attribute parsing supports `+extension` strings directly, `no-` forms for allowed attributes, custom handlers for `arch=`, `cpu=`, `tune=`, and branch protection, and generic option machinery for masks, booleans, and enums.

Function multiversioning parses semicolon-separated feature strings, where the first component is a `+`-separated feature list and later components can include `priority=N`. Feature masks use `aarch64_fmv_feature_data` priority order. Dispatcher creation builds an IFUNC resolver with `(uint64_t, const __ifunc_arg_t *)` parameters, emits a call to `__init_cpu_features_resolver`, reads `__aarch64_cpu_features.features`, inverts that mask, and then emits a chain of feature tests in reverse version order. Each non-default condition returns the address of the version when the inverted feature mask shows no missing bits; the default version returns unconditionally.

Inlining compatibility first requires callee ISA and assembler ISA flags to be subsets of the caller's flags, ignoring ISA mode bits. It then checks PSTATE.SM compatibility using IPA target info when available, rejects incompatible ZA/ZT0 state or clobbers, allows non-strict-align callees into strict-align callers, lets architecturally compatible `always_inline` callees bypass later tuning/code-model checks, and otherwise compares code model, TLS dialect, erratum tri-bools, leaf-frame-pointer tri-bool, and tuning override strings.

Varargs control flow splits by ABI. Windows Arm64 uses a pointer-based `va_list` and initializes it from `nextarg` adjusted by saved GPR varargs size. AAPCS64 builds a five-field `struct __va_list`, initializes stack, GPR top, vector top, and negative offsets in `va_start`, gimplifies `va_arg` by choosing either the GPR or vector save area based on `aarch64_vfp_is_call_or_return_candidate`, falls back to the stack when offsets are exhausted, performs double-word and endian adjustments, and reconstructs HFAs/HVAs element-by-element from the vector save area. Incoming varargs setup saves remaining argument registers into frame memory and records saved sizes in `cfun->machine->frame`.

AAPCS64 call/return classification recursively tests scalar FP, decimal FP, FP8, short vectors, complex FP, arrays, records, and unions. `aapcs_vfp_sub_candidate` returns homogeneous aggregate element counts or `-1`, records PSABI warning flags for historical empty-field and zero-width-bitfield changes, and can simulate old behavior when passed a null warning pointer. `aarch64_vfp_is_call_or_return_candidate` uses this result to decide FP/SIMD register passing and emits at most one PSABI note per main type UID.

SIMD/SVE immediate validation normalizes constants into repeated little-endian byte patterns, adjusts Advanced SIMD big-endian lane order, chooses element or SVE container integer modes, tries FP FMOV encodings, then tests SVE DUP/DUPM or Advanced SIMD MOV/MVN/bitmask encodings according to the requested operation. Predicate immediates accept encoded PTRUE constants, all-zero predicates, and partial PTRUE patterns detected from predicate bit builders.

## State and Data Mutations

- `aarch64_tune_params`, `aarch64_tune`, `selected_arch`, `selected_tune`, `aarch64_sve_vg`, `aarch64_cmodel`, `aarch64_tls_size`, `aarch64_tpidr_register`, and related global option-derived state are set or recomputed by override functions.
- `aarch64_asm_isa_flags` and derived ISA flags are updated through `aarch64_set_asm_isa_flags`, including function-local ISA mode changes in `aarch64_set_current_function`.
- Branch protection globals are mutated by handler callbacks: `aarch_ra_sign_scope`, `aarch64_ra_sign_key`, `aarch_enable_bti`, and `aarch64_enable_gcs`.
- SLS state is stored in static `aarch64_sls_hardening`.
- `aarch64_previous_fndecl` caches the last function for `TARGET_SET_CURRENT_FUNCTION`; it is reset by `aarch64_reset_previous_fndecl`.
- `TREE_TARGET_GLOBALS` on target option nodes is restored or populated by `aarch64_save_restore_target_globals`.
- Function declarations receive `DECL_FUNCTION_SPECIFIC_TARGET` and sometimes `DECL_FUNCTION_SPECIFIC_OPTIMIZATION` nodes during target and target-version attribute validation.
- `aarch64_vector_costs` instances mutate local accumulated state: `m_ops`, `m_sve_gather_scatter_init_cost`, `m_stores_to_vector_load_decl`, `m_stp_sequence_cost`, `m_unrolled_advsimd_*`, `m_num_vector_iterations`, `m_loop_fully_scalar_dup`, duplicate statement counters, body/prologue costs, and suggested unroll factor.
- `cfun->machine->vector_load_decls` is read to detect vector-load initialization patterns; `cfun->machine->frame` varargs save sizes and `cfun->va_list_gpr_size`/`va_list_fpr_size` drive varargs setup.
- `function_abis[ARM_PCS_TLSDESC]` is lazily initialized by `aarch64_tlsdesc_abi_id`.
- `ms_va_list_type_node`, `va_list_type`, `va_list_gpr_counter_field`, and `va_list_fpr_counter_field` are initialized while building builtin `va_list` types.
- Register allocation globals `fixed_regs`, `call_used_regs`, and `operand_reg_set` are updated by `aarch64_conditional_register_usage`.
- FMV resolver generation creates and mutates tree declarations, cgraph nodes, attributes, basic blocks, gimple sequences, edges, temporary vars, aliases, and assembler names.
- `aarch64_update_ipa_fn_target_info` mutates IPA summary bits for SM-fixed statements and ZA/ZT0 clobbers.
- Final prescan writes a `nop` directly to `asm_out_file` when the Cortex-A53 835769 workaround applies.

## Dependencies

This chunk depends on AArch64 builtin namespaces and helpers defined elsewhere, especially `aarch64_general_*`, `aarch64_sve::*`, builtin class constants, and generated RTL patterns such as `gen_aarch64_rsqrte`, `gen_aarch64_rsqrts`, `gen_aarch64_frecpe`, `gen_aarch64_frecps`, `gen_aarch64_pred`, and `gen_cond`.

The vectorizer cost code depends on GCC vectorizer data structures and helpers: `vec_info`, `loop_vec_info`, `stmt_vec_info`, `slp_tree`, `vect_cost_for_stmt`, `vect_cost_model_location`, `STMT_VINFO_*`, `SLP_TREE_*`, `DR_*`, `vect_*` predicates, `vector_costs`, `record_stmt_cost`, `vect_vf_for_cost`, reduction info helpers, and dump infrastructure. It also depends on AArch64 tuning data structures such as `cpu_vector_cost`, `simd_vec_cost`, `sve_vec_cost`, `aarch64_vec_issue_info`, and named Neoverse issue models.

Target option handling depends on option-generated globals and GCC option APIs: `global_options`, `global_options_set`, `cl_target_option_save/restore`, `build_target_option_node`, `build_optimization_node`, `SET_OPTION_IF_UNSET`, `generate_option`, `set_option`, `opt_enum_arg_to_value`, `aarch64_handle_option`, target feature parsers, and target branch-protection validation.

Function multiversioning depends on `config/aarch64/aarch64-option-extensions.def`, `feature_deps::fmv_deps_*`, cgraph function-version metadata, IFUNC support in `targetm.has_ifunc_p`, CPU feature runtime symbols `__init_cpu_features_resolver` and `__aarch64_cpu_features`, and GCC tree/gimple/cfg construction APIs.

ABI and varargs code depends on AAPCS64 constants and helpers: `CUMULATIVE_ARGS`, `aarch64_function_arg_advance`, `aarch64_function_arg_alignment`, `aarch64_vfp_is_call_or_return_candidate`, register counts, `pass_va_arg_by_reference`, `BLOCK_REG_PADDING`, `virtual_incoming_args_rtx`, frame memory helpers, and alias sets.

Mode and immediate logic depends on AArch64 vector classification helpers, SVE predicate utilities, poly-int APIs, `simd_immediate_info`, RTL constant/vector builders, `native_encode_rtx`, `real_from_target`, `aarch64_bitmask_imm`, and target feature predicates like `TARGET_SVE`, `TARGET_SIMD`, `TARGET_SVE2`, `TARGET_SHA3`, and `TARGET_FP_F16INST`.

## Risks and Edge Cases

- The chunk starts after the beginning of the builtin gimple folding function; the local definitions of `new_stmt`, `subcode`, `stmt`, and `gsi` are outside the range.
- Approximate sqrt/division intentionally depend on unsafe math, finite math, no trapping math, tuning flags, and size optimization. A small gating change could alter IEEE-visible behavior or code-size choices.
- SVE approximate sqrt uses predicate masks to avoid zero-input NaNs; scalar/vector non-SVE code uses integer subregs and masks. Mode mismatches here would be correctness-sensitive.
- Vector rotate expansion assumes pseudos can still be created. Reaching it after reload would violate the explicit assertion.
- The vector cost model is heuristic-heavy. It encodes target-specific assumptions about Neoverse rename pressure, SVE predicate overhead, LD/ST pair formation, gather/scatter expansion, multiply-add fusion, boolean compare fusion, and Advanced SIMD versus SVE tie-breaking.
- `aarch64_vector_costs::add_stmt_cost` decrements `count` for store element extractions and rewrites promote/demote counts based on prior state. Bad ordering or reused cost objects could distort costs.
- `aarch64_possible_by_lane_insn_p` is explicitly probabilistic and follows immediate uses. It can under- or over-estimate by-lane opportunities, especially after reassociation.
- Target option parsing mutates global option state while validating attributes and pragmas. The save/restore discipline is critical; missing restoration would leak target settings across functions.
- `aarch64_override_options_internal` caches JSON tuning parameters in static state and parses the user-provided CPU JSON only once per program execution. Changing inputs after the first parse would not be reflected.
- Branch protection and SLS parsing use global state and currently only global SLS settings. Per-function behavior is intentionally not supported here.
- `aarch64_set_current_function` can rebuild function-specific target and optimization nodes when function type attributes imply a different ISA mode. This path mutates the function declaration while compiling it.
- FMV feature masks use a 64-bit mask; adding more than 64 FMV features would require redesign. Priority ordering also depends on table order in `aarch64-option-extensions.def`.
- IFUNC dispatcher conditions use an inverted CPU feature mask. The condition is easy to misread: a version is selected when `(missing_features & required_features) == 0`.
- `aarch64_same_function_versions` accepts a redeclaration without explicit priority as inheriting the old priority, but reports inconsistent explicit nonzero priority values. Merged declaration behavior depends on this convention.
- Inlining rules use IPA summaries conservatively: absence of positive proof means the callee might have target-sensitive properties or clobbers. This avoids invalid inlining but can block profitable cases.
- Symbol classification has code-model-specific offset caps and PIC/GOT behavior. Incorrect classification can cause out-of-range addressing or unnecessary constant-pool/GOT materialization.
- AAPCS64 HFA/HVA classification intentionally emits PSABI notes for historical behavior changes. Suppressing or duplicating these checks could alter user-visible diagnostics.
- `aarch64_gimplify_va_arg_expr` combines register-save offsets, stack fallback, endianness padding, and homogeneous aggregate reconstruction; all are ABI-sensitive and high risk.
- Big-endian handling appears in SVE vector bits, vector immediate byte layout, Advanced SIMD series reversal, and low-lane FMOV handling. These are easy cross-cutting regressions.
- Cortex-A53 erratum logic relies on `recog_data` and restores recog state after looking at the previous instruction. Forgetting this would corrupt later operand queries.
- The line range ends immediately after the initial assertion in `aarch64_mask_from_zextract_ops`; behavior and dependencies of that helper are unresolved in this chunk.

## Unresolved Cross-Chunk References

- The full builtin gimple folding function that ends at lines 16848-16860 begins before this chunk.
- Declarations of many classes, enums, global variables, and tuning tables used here are outside the range, including vector issue/cost structs, `aarch64_tune_params`, `aarch64_asm_isa_flags`, `aarch64_sve_vg`, feature flags, builtin constants, and branch-protection types.
- Definitions of `aarch64_general_*`, `aarch64_sve::*`, target feature parsers, branch-protection parser, JSON tuning loader, tune parameter printers, and many vectorizer predicates are outside this chunk.
- The generated and table-driven FMV feature list comes from `config/aarch64/aarch64-option-extensions.def`, included inside this range but defined elsewhere.
- Runtime CPU feature symbols and resolver ABI details are referenced but not defined here.
- `aarch64_function_arg_alignment`, `aarch64_function_arg_advance`, `num_pcs_arg_regs`, `get_pcs_arg_reg`, and other call ABI helpers are outside this chunk.
- The body of `aarch64_mask_from_zextract_ops` continues after line 24939 and must be covered by the next chunk.
