# Chunk Research: chunk_4182bf37b1ea_0001

Source path: `sources/gcc/gcc/config/arm/arm.cc`
Line range: 1-8266

## Scope And Role

This chunk covers the opening portion of GCC's ARM back end implementation. It establishes target hooks, global ARM architecture/tuning state, option normalization, BPABI/libcall setup, builtin folding dispatch, `va_list` support, function classification, trampoline emission, constant synthesis, return-value placement, AAPCS argument placement, ARM-specific attributes, long-call/sibling-call decisions, and the beginning of PIC address legitimization.

The file is a target implementation unit rather than a narrow library. Many declarations in this chunk are static helpers whose definitions appear either here or in later chunks; many non-static functions are consumed by generated ARM machine descriptions, target hooks, or other ARM backend files through headers.

## APIs And Entry Points

- Target hook registration is concentrated near the start through `#undef/#define TARGET_*` assignments. Hooks wired in this chunk include address legalization, attribute handling, asm output, prologue/epilogue hooks, option hooks, scheduling hooks, costs, function ABI hooks, trampolines, unwind hooks, vectorization hooks, conditional execution support, PIC/TLS helpers, register hooks, and sanitizer/BitInt hooks.
- Attribute API surface is defined by `arm_gnu_attributes` and `arm_attribute_table`. Recognized attributes visible here include `long_call`, `short_call`, `pcs`, `isr`, `interrupt`, `naked`, optional DLL attributes, `notshared`, `cmse_nonsecure_entry`, `cmse_nonsecure_call`, and `Advanced SIMD type`.
- Option lifecycle entry points in this chunk are `arm_option_override`, `arm_option_restore`, `arm_override_options_after_change`, `arm_configure_build_target`, `arm_option_reconfigure_globals`, `arm_options_perform_arch_sanity_checks`, `arm_option_check_internal`, and `arm_option_params_internal`.
- ABI and call hooks implemented here include `arm_function_value`, `arm_libcall_value`, `arm_function_value_regno_p`, `arm_return_in_memory`, `arm_init_cumulative_args`, `arm_function_arg`, `arm_arg_partial_bytes`, `arm_function_arg_advance`, `arm_function_arg_boundary`, `arm_pass_by_reference`, and `arm_function_ok_for_sibcall`.
- Constant and comparison helpers implemented here include `const_ok_for_arm`, `const_ok_for_op`, `const_ok_for_dimode_op`, `arm_split_constant`, `arm_gen_constant`, `optimal_immediate_sequence`, `optimal_immediate_sequence_1`, `emit_constant_insn`, `arm_const_double_prefer_rsbs_rsc`, and `arm_canonicalize_comparison`.
- Trampoline and return-sequence helpers implemented here include `arm_asm_trampoline_template`, `arm_trampoline_init`, `arm_trampoline_adjust_address`, `reg_needs_saving_p`, `use_return_insn`, and `use_simple_return_p`.
- PIC support begins with `legitimate_pic_operand_p`, `require_pic_register`, `calculate_pic_address_constant`, and the first half of `legitimize_pic_address`; `legitimize_pic_address` is incomplete at this chunk boundary.

## Control Flow

- Compilation target setup flows from `arm_option_override`: allocate ISA bitmaps, infer default FPU selection, save current options into `cl_target_option`, call `arm_configure_build_target`, allow subtarget overrides, derive global architecture booleans with `arm_option_reconfigure_globals`, configure tuning flags, validate and normalize ABI/PIC/erratum/prefetch/scheduling/pure-code settings, run architecture sanity checks, run internal option override/check/parameter setup, create target option nodes, register GC roots, and initialize `thumb_flipper`.
- `arm_configure_build_target` resolves `-march`, `-mcpu`, `-mtune`, `-mfpu`, and `-mbranch-protection` into an `arm_build_target`. It prioritizes `-march` for code generation when CPU and arch conflict, uses `-mcpu` for default tuning, derives default CPUs when none is specified, applies FPU and soft-float feature masks, applies implied feature bits, validates tune feature suffixes, and stores architecture profile/tune metadata.
- `arm_option_reconfigure_globals` translates the active ISA bitmap into the many global `arm_arch*`, `arm_fp16_inst`, CDE, CRC, CMSE, LPAE, hardware-divide, Thumb, and quirk booleans used by patterns and helpers. It also resolves default thread-pointer mode and validates TLS stack-protector guard requirements.
- Libcall setup flows through `arm_init_libfuncs`: Linux AAPCS enables sync libcalls; non-BPABI targets return early; BPABI installs AEABI names for floating operations, conversions, long long arithmetic/division, half-float conversions, BFmode null libcalls, fixed-point arithmetic/conversion helpers, synchronization, and the speculation barrier helper.
- Builtin folding dispatch in `arm_gimple_fold_builtin` decodes `DECL_MD_FUNCTION_CODE`, then forwards general builtins to `arm_general_gimple_fold_builtin` and MVE builtins to `arm_mve::gimple_fold_builtin`; successful folds replace the GIMPLE statement.
- Function-kind classification flows through `arm_current_func_type`, caching `arm_compute_func_type` in `cfun->machine->func_type`. The computation combines `volatile`/noreturn-like handling, nested functions, `naked`, `isr`/`interrupt`, interworking, stack alignment for M-profile exception cases, and `cmse_nonsecure_entry`.
- Constant materialization starts with immediate legality checks, then `arm_split_constant` chooses between literal-pool/movw-movt-style loading and inline synthesis. `arm_gen_constant` handles degenerate operations, single-insn constants, bitfield extraction shortcuts, shift/mvn/add/bic/or/xor transformations, and fallback immediate sequence construction.
- AAPCS argument classification flows through `arm_init_cumulative_args`, `aapcs_layout_arg`, `arm_function_arg`, `arm_arg_partial_bytes`, and `arm_function_arg_advance`. It first tries co-processor register candidates for VFP/HFA/HVA cases, then applies AAPCS core register rules C3-C8 including doubleword alignment, register-fit, register/stack split, and stack-only placement.
- Tail-call eligibility in `arm_function_ok_for_sibcall` is a sequence of rejections: prior machine flag block, FDPIC unknown targets, Thumb-1, VxWorks PIC PLT constraints, APCS/VFP long calls, interworking public unresolved declarations, interrupt or CMSE entry functions, CMSE nonsecure calls, mismatched return locations, stack realignment, weak bare-metal AAPCS calls, and lack of a scratch register for descriptor/PAC/long-call indirect tail calls.

## State And Data

- Minipool state begins with `minipool_obstack`, `minipool_startobj`, and `making_const_table`. Definitions of most minipool operations are declared in this chunk but occur later.
- Global target state includes `arm_tune`, `current_tune`, `arm_fpu_attr`, `tune_flags`, `arm_base_arch`, `arm_active_target`, `arm_arch_name`, `arm_pic_register`, and `arm_pcs_default`.
- Architecture feature state is stored in many global booleans/ints such as `arm_arch4`, `arm_arch5t`, `arm_arch6`, `arm_arch7`, `arm_arch8_*`, `arm_arch_thumb1`, `arm_arch_thumb2`, `arm_arch_crc`, `arm_arch_dotprod`, `arm_arch_cmse`, `arm_arch_i8mm`, `arm_arch_bf16`, `arm_arch_cde`, and `arm_arch_cde_coproc`.
- Conditional execution and CC output state is represented by `arm_ccfsm_state`, `arm_current_cc`, `arm_target_insn`, `arm_target_label`, `arm_condexec_count`, `arm_condexec_mask`, and `arm_condexec_masklen`.
- Tuning data in this chunk includes `cpu_tune`, `arm_default_vec_cost`, included `aarch-cost-tables.h`, multiple per-core `cpu_cost_table` instances, and many `tune_params` instances for generic ARM, XScale, Cortex-A/M, Exynos, XGene, PJ4, and related targets.
- AAPCS state is held in `CUMULATIVE_ARGS`: `pcs_variant`, `aapcs_ncrn`, `aapcs_next_ncrn`, `aapcs_reg`, `aapcs_partial`, `aapcs_arg_processed`, `aapcs_cprc_slot`, `aapcs_cprc_failed`, `can_split`, VFP register masks, and legacy `nregs/nargs/named_count`.
- Attribute state includes `arm_pragma_long_calls`, which is modified by `arm_pr_long_calls`, `arm_pr_no_long_calls`, and `arm_pr_long_calls_off`, then consumed by `arm_set_default_type_attributes`.
- GC-managed globals visible here include `speculation_barrier_libfunc`, `va_list_type`, `thumb_flipper`, and `init_optimize`.

## Dependencies

- GCC core dependencies include RTL, trees, GIMPLE, optabs, register allocation, reload, CFG/CFGRtl, scheduling, diagnostics, target hooks, varasm/output, builtins, vectorizer, language hooks, and GC/GTY infrastructure.
- ARM-specific dependencies include `tm_p.h`, `tm-constrs.h`, `arm-builtins.h`, `aarch-common.h`, `aarch-common-protos.h`, generated ISA/FPU/CPU tables such as `all_architectures`, `all_cores`, `all_fpus`, `all_tunes`, and included `aarch-cost-tables.h`.
- Machine-description generated functions and predicates are heavily referenced: examples include `gen_rtx_*`, `gen_addsi3`, `gen_ashrsi3`, `gen_lshrsi3`, `gen_extzv_t2`, `gen_calculate_pic_address`, `arm_emit_movpair`, `arm_not_operand`, `arm_add_operand`, `arm_const_double_by_immediates`, and many target macros.
- ABI logic depends on GCC type-layout APIs such as `TYPE_MODE`, `TYPE_SIZE`, `TYPE_ALIGN`, `int_size_in_bytes`, `DECL_FIELD_ABI_IGNORED`, `cxx17_empty_base_field_p`, `stdarg_p`, `TREE_CODE`, and function/call argument iterators.
- PIC/FDPIC logic depends on symbol binding/visibility helpers, `cfun->machine->pic_reg`, `crtl->uses_pic_offset_table`, `arm_load_pic_register`, `arm_pic_static_addr`, `NEED_GOT_RELOC`, and target flags such as `TARGET_FDPIC`, `TARGET_VXWORKS_RTP`, and `arm_pic_data_is_text_relative`.

## Risks And Edge Cases

- Option setup is order-sensitive. `arm_configure_build_target`, subtarget overrides, `arm_option_reconfigure_globals`, and `arm_options_perform_arch_sanity_checks` mutate overlapping globals; moving checks earlier or later can change diagnostics or enabled ISA bits.
- ABI classification has explicit compatibility-warning paths for GCC 7.1, 9.1, 10.1, and 12.1 behavior changes. The HFA/HVA and doubleword-alignment logic intentionally simulates older behavior in places; small changes can silently break ABI compatibility.
- AAPCS co-processor allocation is stateful and once a CPRC candidate fails for a slot, later candidates for that slot are forced to stack. This matches ABI rules but is easy to break if `aapcs_arg_processed`, `aapcs_cprc_slot`, or `aapcs_cprc_failed` are reset incorrectly.
- `arm_comp_type_attributes` appears to have a fragile ISR comparison block: after checking `type2` for `"isr"`, the fallback lookup for `"interrupt"` assigns to `l1` rather than `l2`. This may be intentional historical code or a latent typo; it needs cross-checking with tests and later chunks before treating as a defect.
- Constant synthesis is highly target-sensitive. It mixes ARM rotated immediates, Thumb-2 modified immediates, MOVT/MOVW availability, reload/reorg timing, conditional execution, and literal-pool cost thresholds. Regressions may appear only for specific ISA, optimization, and reload states.
- `require_pic_register` can be called during cost estimation and therefore contains guards to avoid marking functions as PIC users too early. Side effects here are subtle, especially during GIMPLE vs RTL expansion and PHI expansion.
- CMSE attributes reject functions that pass arguments or return values on the stack. The check manually simulates argument layout and is sensitive to the same AAPCS state-machine details as real call expansion.
- Tail-call eligibility incorporates security features, function descriptors, static chains, return-value register equivalence, and PIC/FDPIC constraints. Relaxing any condition risks wrong-code across ABI boundaries.

## Unresolved Cross-Chunk References

- `legitimize_pic_address` starts in this chunk and continues after line 8266. The handling of `CONST` base/offset decomposition, TLS/PIC cases, and final return behavior must be read in the next chunk.
- Many forward declarations from lines 96-332 are not defined in this chunk, including frame layout, prologue/epilogue, minipool reorg, operand printing, cost models, address validation, vectorization hooks, unwind output, register-class hooks, section handling, and several security/stack-protector helpers.
- `arm_md_asm_adjust`, `arm_load_pic_register`, `arm_pic_static_addr`, `arm_strip_name_encoding`, `arm_loop_unroll_adjust`, `arm_predict_doloop_p`, `arm_mangle_type`, invalid-operation diagnostics, fenv expansion, vector mode hooks, ASAN offset, stack guard, BitInt info, and noce/mode-change helpers are referenced via hooks or calls but not defined in this chunk.
- The minipool subsystem is only initialized here; the actual literal-pool placement and reorganization algorithms are later.
- Prologue/epilogue and frame-offset helpers such as `arm_get_frame_offsets`, `arm_compute_frame_layout`, `arm_compute_static_chain_stack_bytes`, and save-mask computation are declared or used here but require later chunks for full behavior.
- Builtin implementations referenced by `arm_gimple_fold_builtin`, such as `arm_general_gimple_fold_builtin`, `arm_mve::gimple_fold_builtin`, `arm_init_builtins`, `arm_expand_builtin`, and `arm_builtin_decl`, are outside this chunk.
