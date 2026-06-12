# Research: sources/gcc/gcc/config/arm/arm.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4182bf37b1ea_0001: lines 1-8266
- chunk_a3b554938608_0002: lines 8267-17275
- chunk_6710564e022e_0003: lines 17276-26189
- chunk_2ff75285aa1b_0004: lines 26190-35070
- chunk_34c0c226f163_0005: lines 35071-36121

## Synthesized Findings

### chunk_4182bf37b1ea_0001 lines 1-8266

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


### chunk_a3b554938608_0002 lines 8267-17275

# Chunk Research: chunk_a3b554938608_0002

Source path: `sources/gcc/gcc/config/arm/arm.cc`
Line range: 8267-17275

## Scope Notes

This chunk begins in the tail of `legitimize_pic_address` and then covers a broad middle section of the ARM backend: stack protector TLS canary addressing, Thumb prologue helper register selection, PIC/FDPIC address materialization, ARM/Thumb address legality and address legalization, TLS model expansion, constant legality, RTX and instruction cost hooks, scheduler cost/reorder hooks, SIMD immediate/vector construction helpers, coprocessor/NEON/MVE memory predicates, load/store multiple peephole recognition and generation, inline block-copy expansion, condition-code mode selection, DImode compare expansion, reload-time halfword helpers, ABI padding/pass-in-stack decisions, and the beginning of LDRD/STRD peephole operand validation.

The requested line range ends inside `gen_operands_ldrd_strd`; that function's completion and any following users are cross-chunk references.

## APIs and Entry Points

- `arm_stack_protect_tls_canary_mem(bool reload)` emits hard thread-pointer loads and returns an `SImode` MEM at `tp + arm_stack_protector_guard_offset`.
- Thumb-1 prologue/epilogue helpers include `thumb1_prologue_unused_call_clobbered_lo_regs`, `thumb1_epilogue_unused_call_clobbered_lo_regs`, and `thumb_find_work_register`; these inspect DF live sets and pushed-register masks to find scratch registers.
- PIC/FDPIC helpers include `arm_load_pic_register`, `arm_is_segment_info_known`, and `arm_pic_static_addr`; they emit GOT, GOTOFF, or PC-relative sequences using `pic_labelno`, `UNSPEC_PIC_LABEL`, `UNSPEC_GOTSYM_OFF`, `UNSPEC_SYMBOL_OFFSET`, and FDPIC register state.
- Address predicates include `arm_address_register_rtx_p`, `arm_legitimate_address_outer_p`, `thumb2_legitimate_address_p`, `arm_legitimate_index_p`, `thumb2_legitimate_index_p`, `thumb1_base_register_rtx_p`, `thumb1_legitimate_address_p`, `thumb_legitimate_offset_p`, and the target hook wrapper `arm_legitimate_address_p`.
- Address and TLS legalization APIs include `arm_load_tp`, `legitimize_tls_address`, `arm_legitimize_address`, `thumb_legitimize_address`, and `arm_tls_referenced_p`.
- Constant and memory-force hooks include `arm_legitimate_constant_p`, `thumb_legitimate_constant_p`, `arm_legitimate_constant_p_1`, and `arm_cannot_force_const_mem`.
- Cost and scheduling hooks include `arm_rtx_costs`, `arm_insn_cost`, `arm_address_cost`, `arm_register_move_cost`, `arm_memory_move_cost`, `arm_builtin_vectorization_cost`, `arm_sched_reorder`, `arm_adjust_cost`, and branch-cost variants for default, Cortex-A5, Cortex-M, and Cortex-M7 tuning.
- SIMD/vector helpers include `vfp3_const_double_rtx`, `simd_immediate_valid_for_move`, `neon_immediate_valid_for_logic`, `neon_immediate_valid_for_shift`, `neon_output_logic_immediate`, `neon_output_shift_immediate`, `neon_pairwise_reduce`, `mve_bool_vec_to_const`, `neon_make_constant`, `neon_expand_vector_init`, `neon_lane_bounds`, `arm_const_bounds`, and `neon_element_bits`.
- Predicate helpers include `arm_coproc_mem_operand_wb`, `arm_coproc_mem_operand`, `arm_coproc_mem_operand_no_writeback`, `mve_vector_mem_operand`, `neon_vector_mem_operand`, `mve_struct_mem_operand`, `neon_struct_mem_operand`, `neon_vcmla_lane_prepare_operands`, `arm_eliminable_register`, `coproc_secondary_reload_class`, `symbol_mentioned_p`, `label_mentioned_p`, `tls_mentioned_p`, and `arm_cannot_copy_insn_p`.
- Multi-register memory APIs include `adjacent_mem_locations`, `ldm_stm_operation_p`, `load_multiple_operation`, `store_multiple_operation`, `multi_register_push`, `load_multiple_sequence`, `store_multiple_sequence`, `arm_gen_load_multiple`, `arm_gen_store_multiple`, `gen_ldm_seq`, `gen_stm_seq`, and `gen_const_stm_seq`.
- Block copy APIs include `arm_gen_cpymemqi`, `gen_cpymem_ldrd_strd`, and helpers for unaligned straight/loop copying.
- Compare/reload/ABI APIs include `arm_decompose_di_binop`, `arm_select_dominance_cc_mode`, `arm_select_cc_mode`, `arm_gen_compare_reg`, `arm_gen_return_addr_mask`, `arm_reload_in_hi`, `arm_reload_out_hi`, `arm_must_pass_in_stack`, `arm_function_arg_padding`, `arm_pad_reg_upward`, `offset_ok_for_ldrd_strd`, `operands_ok_ldrd_strd`, and the opening part of `gen_operands_ldrd_strd`.

## Control Flow

The initial partial block finishes a PIC address legalization path by recursively legitimizing base and offset pieces, forcing illegal constant offsets into registers, and handling wide integer/soft-float modes with an emitted `addsi3` when a raw `PLUS` address would not be safe.

PIC setup is split by ABI and ISA mode. `arm_load_pic_register` exits early when no PIC offset table is needed, a single PIC base is used, or FDPIC is active. VxWorks RTP uses named GOT base/index symbols. The generic path creates a synthetic PIC label number, builds an UNSPEC-based PC-relative GOT offset, then emits either a unified ARM/Thumb-2 load or Thumb-1 sequences that may need `thumb_find_work_register` when the PIC register is high. The helper always emits `emit_use(pic_reg)` to protect the PIC register against life analysis around nonlocal control flow.

FDPIC static address generation first tries to classify a symbol as text/read-only or data using `arm_is_segment_info_known`. Unknown nonfunction FDPIC symbols use GOT relocation pessimistically. Known functions and writable objects use GOTOFF plus the FDPIC register. Non-FDPIC, non-symbol, or read-only cases use a PC-relative label/offset sequence.

Address legitimacy dispatches by ISA mode. ARM state accepts base registers, supported auto-increment/decrement forms, post/pre-modify by a legal index, minipool labels after reload, selected constant-pool symbols, and register-plus-index forms. Thumb-2 has similar structure but tighter auto-modify and offset ranges, MVE vector special cases, and no register post-modify except through the dedicated MVE predicate. Thumb-1 uses low-register/SP/frame/arg-pointer restrictions, rejects certain pre-reload subword frame/arg references, and has limited positive offsets by mode size.

TLS legalization branches by `SYMBOL_REF_TLS_MODEL`. Global-dynamic and local-dynamic models either use GNU2 descriptor sequences plus `arm_load_tp` or construct libcall blocks to `__tls_get_addr`. Initial-exec emits a GOT/TLS load sequence and then adds the thread pointer. Local-exec forms a TLS LE constant and adds it to the thread pointer. FDPIC variants add the FDPIC register and restore it around soft thread-pointer calls.

`arm_legitimize_address` handles TLS first, delegates to Thumb-1 when appropriate, then rewrites problematic `PLUS`, `MINUS`, and absolute constant addresses before re-running PIC legalization on the original expression. `thumb_legitimize_address` focuses on out-of-range constant offsets and register ordering, then also re-runs PIC legalization.

Cost computation routes Thumb-1 to separate speed/size estimators and otherwise enters a large `arm_rtx_costs_internal` switch. It models SET, MEM, PARALLEL load/store multiple, arithmetic, division/libcalls, comparisons, extensions, constants, SIMD constants, FP conversions, FMA, calls, and asm operands. Cost paths depend heavily on `current_tune->insn_extra_cost`, `current_tune->addr_mode_costs`, target feature flags, and whether the caller is optimizing for speed or size.

Scheduler hooks apply CPU-specific tweaks before generic dependency handling. Cortex-A7 reorders ready lists to place older-only dual-issue instructions before younger-capable ones. XScale, Cortex-A9, and FA726TE adjust dependency costs for shifted operands, FP MAC dependencies, CPSR dependencies, and branch/call/load-after-store heuristics.

SIMD immediate recognition converts constants to byte patterns and classifies them into NEON/MVE immediate encodings, with special handling for FP vectors, MVE 128-bit restrictions, and big-endian duplicate-only vectors. Vector initialization first tries direct VMOV/VDUP/constant-pool forms, then splats, patches a single varying lane, or falls back to stack construction.

The load/store-multiple peephole path first recognizes candidate sequences by extracting base registers, offsets, volatility, register ordering, SP/base hazards, and target-specific profitability. Generation either builds a `PARALLEL` LDM/STM with optional writeback or emits scalar moves when profitability says not to use multiple transfer. Public peephole expanders reorder memory/register operands as needed and emit setup adds for out-of-range base offsets.

Block copy expansion handles small constant copies only. Aligned copies use LDM/STM-sized groups and byte/halfword tail stores. Unaligned copies choose straight-line or looped unaligned load/store sequences depending on size optimization and length, using interleaving to hide latency. `gen_cpymem_ldrd_strd` prefers DImode LDRD/STRD-style moves when alignment and volatility allow, falling back to `arm_gen_cpymemqi` when neither source nor destination is aligned enough.

Condition-code selection maps compare expressions to specialized CC modes for floating point, swapped shifter compares, reverse subtract compares, dominance/conditional comparisons, Thumb-1 bit tests, flag-setting arithmetic, carry/borrow patterns, and DImode synthesized comparisons. `arm_gen_compare_reg` emits either a DImode compare sequence or a direct compare into `CC_REGNUM`, with special RSB-mode scratch handling.

Reload-time halfword helpers synthesize HImode loads/stores as byte operations when direct HImode register moves or memory forms are unavailable. They resolve spilled pseudo stack slots, split complex addresses into legal base-plus-small-offset forms, avoid scratch/output overlap, and handle byte order when combining or splitting two bytes.

The final ABI helpers decide stack passing and register/stack padding for AAPCS vs legacy APCS, especially big-endian small aggregates, complex, fixed-point, and integral values. LDRD/STRD validation then starts: offsets, register pair legality, alignment, immediate-offset MEM recognition, RAW/WAW load hazards, and constant-store register repair are checked before the function continues beyond this chunk.

## State and Data Dependencies

- Global/target state: `flag_pic`, `pic_labelno`, `crtl->uses_pic_offset_table`, `cfun->machine->pic_reg`, `arm_pic_register`, `arm_stack_protector_guard_offset`, `TARGET_*` feature predicates, `arm_disable_literal_pool`, `arm_ld_sched`, `arm_tune`, `arm_tune_xscale`, `fix_cm3_ldrd`, `unaligned_access`, `optimize`, and `optimize_size`.
- GCC RTL state: many paths emit instructions directly with `emit_insn`, `emit_move_insn`, `emit_set_insn`, `emit_jump_insn`, `emit_libcall_block`, and sequence delimiters. Address and copy helpers mutate or replace RTX operands passed by pointer.
- Reload/LRA state: address predicates and reload helpers depend on `reload_in_progress`, `reload_completed`, `lra_in_progress`, `reg_renumber`, `reg_equiv_mem`, `reg_equiv_address`, and `find_replacement`.
- Dataflow state: Thumb prologue/epilogue scratch discovery reads `df_get_live_out`/`df_get_live_in` for entry/exit blocks.
- Tuning tables: cost and scheduler decisions rely on `current_tune->insn_extra_cost`, `addr_mode_costs`, `vec_costs`, `sched_adjust_cost`, and generated instruction attributes such as `get_attr_type`, `get_attr_shift`, and `get_attr_conds`.
- ABI/type state: FDPIC segment classification and argument padding query trees, declarations, section attributes, `decl_readonly_section`, `compute_reloc_for_constant`, `int_size_in_bytes`, and type predicates.
- Endianness state: SIMD boolean packing, byte-tail copies, reload halfword synthesis, return-in-MSB behavior, and AAPCS padding all branch on `BYTES_BIG_ENDIAN`.

## Dependencies

This chunk depends on GCC middle-end and backend APIs for RTL construction, machine modes, tree/declaration inspection, libcall expansion, reload metadata, instruction recognition, scheduler attributes, vector constants, and target hooks. It also depends on ARM machine-description-generated functions and predicates such as `gen_pic_load_addr_unified`, `gen_addsi3`, `gen_load_tp_hard`, `gen_tlscall`, `gen_unaligned_loadsi`, `gen_cbranchsi4`, `gen_movhi`, `gen_rsb_imm_compare_scratch`, `load_multiple_operation`, `store_multiple_operation`, and many CC/UNSPEC constants defined elsewhere.

The code is tightly coupled to ARM, Thumb-1, Thumb-2, VFP, NEON, MVE, TLS, FDPIC, VxWorks RTP, AAPCS/APCS, and CPU tuning feature macros. Many helpers are referenced by `.md` patterns and target hook tables outside this chunk, so their observable API includes exact operand mutation and boolean rejection behavior, not just return values.

## Risks and Edge Cases

- The chunk starts and ends mid-feature: the beginning of `legitimize_pic_address` and the end of `gen_operands_ldrd_strd` are not visible here, so assumptions about their full invariants require adjacent chunks.
- PIC/FDPIC code relies on synthetic label numbers and UNSPEC forms that must remain consistent with machine-description splitters and assembler output; copying or reordering these incorrectly can produce invalid PC-relative relocations.
- Address predicates are phase-sensitive. The same RTX can be accepted or rejected depending on reload/LRA state, strictness, MVE/NEON mode, literal-pool settings, and whether frame/arg/virtual registers have been eliminated.
- Several decisions intentionally reject otherwise plausible forms to avoid reload failures, unpredictable ARM architectural behavior, Cortex-M3 LDRD errata, interrupted LDM stack corruption, or Thumb-1 high-register constraints.
- Cost modeling contains many approximate constants and CPU-specific heuristics. Changes can affect instruction selection, scheduling, vectorization profitability, and code size in nonlocal ways.
- SIMD immediate recognition has explicit limitations: big-endian non-duplicate vectors are rejected, MVE requires 128-bit vector constants, and one path asserts 64-bit `HOST_WIDE_INT` for immediate class 17.
- Block copy and LDRD/STRD expansion assume small constant lengths and carefully track alignment, volatility, and byte order. Incorrect MEM offsets or automodify offsets could silently generate wrong copies.
- Reload halfword helpers are scratch-register fragile. They rely on DImode scratch allocation conventions and careful overlap checks; changes here risk clobbering the value being loaded/stored or the address base.
- ABI padding behavior differs subtly between AAPCS and legacy APCS, and between big- and little-endian targets; small aggregate and fixed/complex types are special cases.

## Unresolved Cross-Chunk References

- The chunk begins at line 8267 inside the previous `legitimize_pic_address` implementation. Earlier handling for the `orig` address forms, parameters such as `pic_reg` and `compute_now`, and calls into `arm_pic_static_addr` are outside this chunk.
- Prologue save-mask computation that guarantees `thumb_find_work_register` has a usable pushed register is referenced but not visible.
- Target hook registration for the functions in this chunk is outside the range, so exact hook table wiring must be verified in other chunks.
- Machine-description patterns and generated `gen_*` functions used throughout this chunk are not defined here; their operand constraints are essential to validate emitted RTL.
- The full implementations of `load_multiple_operation`, `store_multiple_operation`, `multi_register_push`, and some adjacent multi-register recognizers are partly obscured by the range size and should be reconciled with neighboring chunks when merging.
- `gen_operands_ldrd_strd` continues past line 17275; the final repair paths for illegal ARM register pairs, any final operand mutation, and its return conditions are unresolved here.


### chunk_6710564e022e_0003 lines 17276-26189

# Chunk Research: chunk_6710564e022e_0003

Source path: `sources/gcc/gcc/config/arm/arm.cc`
Line range: 17276-26189

## Scope

This chunk covers a broad middle section of the ARM GCC backend. It starts inside the LDRD/STRD operand-validation helpers, then defines the minipool/literal-pool machinery, ARMv8-M CMSE register clearing, late machine reorg passes, call and move assembly output helpers, function prologue/epilogue and frame-layout generation, operand/address printers, condition-code and IT-block finalization, hard-register target hooks, and a few NEON/MVE register-copy helpers. The chunk ends at the beginning of `thumb1_emit_multi_reg_push`, so Thumb-1 push implementation is only partially visible here.

## APIs And Entry Points

- `valid_operands_ldrd_strd` validates pairs of word accesses for combining into LDRD/STRD. It checks same base register, increasing consecutive offsets, alignment, no `SUBREG` register operands, and delegates final register/address legality to `operands_ok_ldrd_strd`, whose body begins before this chunk.
- `arm_print_value` is a debug-dump helper for constants and symbolic RTL used by minipool diagnostics.
- Minipool internals are represented by `minipool_node` and `minipool_fixup` plus globals `minipool_vector_head`, `minipool_vector_tail`, `minipool_vector_label`, `minipool_pad`, `minipool_fix_head`, `minipool_fix_tail`, and `minipool_barrier`.
- `arm_load_function_descriptor` emits FDPIC descriptor loads: function address into a new pseudo and GOT address into `FDPIC_REGNUM`.
- Minipool functions include `get_jump_table_size`, `get_label_padding`, `add_minipool_forward_ref`, `add_minipool_backward_ref`, `assign_minipool_offsets`, `dump_minipool`, `create_fix_barrier`, `push_minipool_barrier`, `push_minipool_fix`, and `note_invalid_constants`.
- Constant materialization cost helpers include `arm_max_const_double_inline_cost`, `arm_const_double_inline_cost`, `arm_const_double_by_parts`, and `arm_const_double_by_immediates`.
- CMSE helpers include `comp_not_to_clear_mask_str_un`, `compute_not_to_clear_mask`, `cmse_clear_registers`, and `cmse_nonsecure_call_inline_register_clear`.
- Late reorg entry points are `thumb1_reorg`, `thumb2_reorg`, and `arm_reorg`. `arm_reorg` is the central pass in this chunk.
- Assembly-output helpers include `arm_output_multireg_pop`, `vfp_output_vstmd`, `output_call`, `output_move_double`, `output_move_quad`, `output_move_vfp`, `output_move_neon`, `output_add_immediate`, `output_multi_immediate`, `arithmetic_instr`, `shift_op`, `output_ascii_pseudo_op`, and the NEON/MVE move length and addressing helpers.
- Frame/prologue APIs include `arm_compute_save_reg0_reg12_mask`, `arm_compute_save_core_reg_mask`, `thumb1_compute_save_core_reg_mask`, `arm_get_vfp_saved_size`, `output_return_instruction`, `arm_asm_declare_function_name`, `arm_poke_function_name`, `arm_output_function_prologue`, `arm_output_function_epilogue`, push/pop emitters, `arm_compute_frame_layout`, `arm_compute_initial_elimination_offset`, `arm_can_eliminate`, stack probing helpers, and `arm_expand_prologue`.
- Final-output target hooks include `arm_print_operand`, `arm_print_operand_address`, `arm_print_operand_punct_valid_p`, `arm_assemble_integer`, constructor/destructor assembly hooks, condition-code mapping, `thumb2_final_prescan_insn`, `arm_final_prescan_insn`, and `thumb2_asm_output_opcode`.
- Register/mode target hooks include `arm_fixed_condition_code_regs`, `arm_hard_regno_nregs`, `arm_hard_regno_mode_ok`, `arm_modes_tieable_p`, `arm_regno_class`, `arm_debugger_arg_offset`, `arm_promoted_type`, `arm_scalar_mode_supported_p`, `arm_excess_precision`, and `arm_floatn_mode`.
- The visible NEON tail helpers are `neon_disambiguate_copy`, `neon_split_vcombine`, and `number_of_first_bit_set`.

## Control Flow

The minipool flow is driven by `arm_reorg`. It optionally performs CMSE nonsecure-call clearing, runs `thumb1_reorg` or `thumb2_reorg` when appropriate, splits unsplit insns at `-O0`, then returns early if literal pools are disabled. Otherwise it scans the function instruction stream, tracks byte addresses with `get_attr_length`, label padding, and jump-table sizes, records barriers, and records constants that must be moved into literal pools. It then groups fixups into pools by trying forward references first, backing up to a natural barrier when possible, or inserting a new jump/barrier with `create_fix_barrier`. It assigns offsets, retries backward references, rewrites each fixup operand into a `MEM` of `LABEL_REF + offset`, emits the pool with `dump_minipool`, and finally marks `cfun->machine->after_arm_reorg`.

`thumb1_reorg` scans basic blocks ending in `cbranchsi4_insn`, looks backward for a low-register move that feeds a zero comparison, rewrites that move as subtraction by zero so the condition flags are set, and retargets the branch comparison operand. `thumb2_reorg` recomputes block information and dataflow, walks blocks backward with live CC state, and converts eligible 32-bit RTL sets into flag-clobbering variants when CC is dead and the selected Thumb-2 encoding can be shorter. It handles arithmetic, logical, shift, rotate, negate, and immediate move cases, including swapped operands for commutative binary ops.

CMSE nonsecure-call cleanup is a late scan over every basic block and call insn. For call patterns carrying `UNSPEC_NONSECURE_MEM`, it builds a bitmap of registers to clear, removes the function-address register and argument/result registers from that bitmap, computes padding-bit masks for aggregate arguments, emits a blockage, clears the low bit of the target address with shifts, optionally saves callee-saved core/VFP state for Armv8.1-M FPCXT paths, calls `cmse_clear_registers`, inserts the sequence before the call, widens narrow integer return values after the call, and restores any saved state after the call.

Prologue generation starts from `arm_expand_prologue`, which consumes frame offsets computed by `arm_compute_frame_layout`. It handles naked functions, CMSE entry argument widening, stack realignment functions, static-chain/IP preservation, PAC/BTI emission, APCS frame setup, FPCXTNS save for CMSE entry functions, pretend-argument saves, interrupt LR adjustment, core/VFP register saves, optional stack probing, static-chain recovery, final SP adjustment, Thumb-2 frame-pointer setup, PIC register setup, scheduling blockages, and LR-save-elimination state.

Return and epilogue output is split between RTL emitters and assembly output. `output_return_instruction` emits textual restore/return sequences for naked, noreturn, interrupt, interworked, exception, CMSE entry, and ordinary returns. `arm_output_function_epilogue` emits Thumb-1 call-via-register trampolines and asserts consistency for 32-bit returns. Push/pop emitters build recognizable RTL patterns plus explicit CFA notes so unwind info follows stack updates even when the architectural instruction is represented by an `UNSPEC` or multi-register parallel.

Final instruction emission uses two related mechanisms. `thumb2_final_prescan_insn` scans ahead from Thumb-2 `COND_EXEC` insns and records an IT block mask/count. `thumb2_asm_output_opcode` emits the actual `it...` directive when the next opcode is output. Separately, `arm_final_prescan_insn` implements the older ARM conditionalization FSM that can suppress a short branch and predicate the skipped insns, updating `arm_ccfsm_state`, `arm_target_label`, `arm_target_insn`, and `arm_current_cc`.

## State And Data

- Minipool state is mutable global state within this backend pass. `Mnode` stores pool-entry ordering, address constraints, refcounts, emitted offsets, values, modes, and sizes. `Mfix` stores insn locations, operand pointers to rewrite, forward/backward reach, and chosen pool nodes.
- `minipool_pad` is set when an 8-byte entry may force pool padding; forward-reference max-address calculations subtract it.
- CMSE clearing uses `sbitmap` register bitmaps and `uint32_t padding_bits_to_clear[NUM_ARG_REGS]` masks. Aggregate traversal updates `regno` and `last_used_bit` by reference so nested struct/union fields can share ABI register placement state.
- Frame layout is cached in `cfun->machine->stack_offsets`. This chunk computes `saved_args`, `frame`, `saved_regs_mask`, `saved_regs`, `soft_frame`, `locals_base`, and `outgoing_args`, with alignment and extra padding-register choices included.
- Function-specific machine state touched here includes `after_arm_reorg`, `return_used_this_function`, `lr_save_eliminated`, `static_chain_stack_bytes`, `pacspval_needed`, `uses_anonymous_args`, and Thumb-1 `call_via` labels.
- Final condition state uses globals such as `arm_ccfsm_state`, `arm_current_cc`, `arm_target_label`, `arm_target_insn`, `current_insn_predicate`, `arm_condexec_count`, `arm_condexec_mask`, and `arm_condexec_masklen`.

## Dependencies

This chunk depends heavily on GCC RTL, CFG, dataflow, target hook, and assembler-output APIs: `rtx`, `rtx_insn`, `tree`, `basic_block`, `sbitmap`, `emit_insn`, `emit_move_insn`, `output_asm_insn`, `extract_insn_cached`, `extract_constrain_insn`, `preprocess_constraints`, `which_op_alt`, `df_analyze`, `df_simulate_*`, `FOR_EACH_BB_FN`, `FOREACH_FUNCTION_ARGS`, and frame-note helpers.

It also depends on ARM target macros, generated recognizer attributes, and machine description patterns: register numbers, `TARGET_ARM`, `TARGET_THUMB1`, `TARGET_THUMB2`, `TARGET_LDRD`, `TARGET_VFP_BASE`, `TARGET_NEON`, `TARGET_HAVE_MVE`, `TARGET_HAVE_FPCXT_CMSE`, `TARGET_FDPIC`, `TARGET_APCS_FRAME`, `ARM_DOUBLEWORD_ALIGN`, `get_attr_length`, `get_attr_pool_range`, `get_attr_neg_pool_range`, `get_attr_predicable`, `get_attr_conds`, generated `gen_*` patterns, and condition-code modes such as `E_CCmode`, `E_CCFPmode`, and `E_CC_SWPmode`.

Several routines call helpers or inspect state defined outside this chunk: LDRD/STRD predicates before the chunk, ABI argument helpers, PIC/FDPIC helpers, CMSE entry return clearing helpers, PAC/BTI predicates, VFP/NEON/MVE mode predicates, unwind output hooks, section/constructor hooks, and Thumb-1 prologue/epilogue helper functions around the chunk boundary.

## Risks And Edge Cases

- Minipool placement is address-sensitive. Incorrect instruction lengths, jump-table sizes, label padding, or 8-byte alignment assumptions can put literal loads out of range or create invalid control flow around inserted barriers.
- `add_minipool_backward_ref` and `add_minipool_forward_ref` mutate a doubly linked list while reusing equal constants by refcount. Refcount underflow, stale offsets, or a missed `min_address`/`max_address` tightening would corrupt pool emission.
- `note_invalid_constants` rewrites operand locations captured from recog data. It assumes memory-OK alternatives are used intentionally to admit constants through reload and that later pool rewriting will produce valid assembly.
- CMSE clearing is security-sensitive. Aggregate padding analysis must match AAPCS register assignment, and the clearing paths differ for Thumb-1 low-register constraints, VFP, FPCXT, lazy FP save/restore, and nonsecure-call address registers.
- Several CMSE paths carry comments that unwind/debug information is intentionally disabled or approximate around inserted push/pop sequences. That is a correctness tradeoff for debugger fidelity.
- Prologue/epilogue code is coupled to `arm_compute_frame_layout`, unwind notes, stack probing, frame-pointer elimination, shrink wrapping, PAC/BTI, interrupt modes, APCS frames, and PIC setup. Small changes can break CFA tracking or ABI-mandated stack alignment.
- Push/pop emitters use multi-register `UNSPEC` patterns with separate `REG_FRAME_RELATED_EXPR` notes. The architectural instruction and unwind expression can diverge if masks, stack offsets, or PAC pseudo-register substitution are changed inconsistently.
- `arm_print_operand` and `arm_print_operand_address` are final assembly choke points. Unsupported operand codes call `output_operand_lossage` or `gcc_unreachable`; bad RTL reaching final can become hard compiler failures.
- The final conditionalization FSM is fragile because it scans neighboring insns, labels, barriers, returns, and calls after scheduling. It avoids conditional calls on `arm_arch5t` because of interworking constraints and must restore recog data after scanning.
- Hard-register mode policy has target-specific restrictions for Thumb-1 low registers, LDRD even register pairs, CDE/MVE, VFP single/double/quad alignment, and opaque NEON structure modes. Incorrect acceptance can lead to unmatchable reloads or invalid instruction operands.

## Unresolved Cross-Chunk References

- The requested range starts inside the preceding LDRD/STRD helper sequence. Definitions for `mem_ok_for_ldrd_strd`, `align_ok_ldrd_strd`, `operands_ok_ldrd_strd`, and the start of the current logical function are outside this chunk.
- Minipool obstack setup, `minipool_startobj`, and target option variables such as `arm_disable_literal_pool`, `making_const_table`, and `arm_ld_sched` are defined elsewhere.
- Many `gen_*` RTL constructors and recognizer codes referenced here are generated from ARM machine description files, not visible in this chunk.
- ABI helpers such as `arm_init_cumulative_args`, `arm_function_arg`, `arm_function_arg_advance`, `ARM_NUM_REGS`, and register-save predicates are defined outside this range.
- The CMSE nonsecure-entry return-clearing path referenced by comments and `output_return_instruction` is not fully visible here.
- `thumb1_emit_multi_reg_push` begins at the very end of the range, so its body and any follow-on Thumb-1 prologue routines must be read in the next chunk.
- Global target hook registration that wires these static functions into GCC is outside this chunk.


### chunk_2ff75285aa1b_0004 lines 26190-35070

# Chunk Research: chunk_2ff75285aa1b_0004

Source path: `sources/gcc/gcc/config/arm/arm.cc`  
Line range: 26190-35070

## Scope And Role

This chunk is a large middle-to-late slice of GCC's ARM back end implementation. It starts inside the tail of a Thumb-1 multi-register push helper and ends in the comment that introduces the decrementing-counter half of MVE DLSTP validation. The visible code covers function frame teardown and Thumb-1 prologue/epilogue expansion, assembler output hooks, target option switching, C++ ABI hooks, vector mode and permutation support, atomic expansion, memset expansion, branch protection helpers, section selection for pure-code, coprocessor and LDRD address validation, BF16 diagnostics, and the beginning of MVE low-overhead-loop and tail-predication analysis.

The chunk is mostly target hook implementations and helper routines for RTL expansion, final assembly emission, scheduling, unwind directives, and function-specific target attributes. It depends heavily on target macros and generated `gen_*` functions from ARM machine descriptions.

## APIs And Entry Points

Visible externally callable or target-hook-facing functions include:

- Thumb/frame control: `thumb1_final_prescan_insn`, `thumb_shiftable_const`, `thumb1_unexpanded_epilogue`, `arm_return_addr`, `arm_init_expanders`, `arm_change_mode_p`, `thumb_compute_initial_elimination_offset`, `thumb1_expand_prologue`, `cmse_nonsecure_entry_clear_before_return`, `thumb2_expand_return`, `thumb1_expand_epilogue`, `arm_expand_epilogue`, `thumb1_output_interwork`.
- Assembly output helpers: `thumb_load_double_from_address`, `thumb_output_move_mem_multiple`, `thumb_call_via_reg`, `thumb_expand_cpymemqi`, `thumb_reload_out_hi`, `arm_strip_name_encoding`, `arm_asm_output_labelref`, `arm_emit_eabi_attribute`, `arm_print_tune_info`, `arm_output_fn_unwind`, `arm_output_shift`, `arm_output_casesi`, `thumb1_output_casesi`, `thumb2_output_casesi`, `arm_declare_function_name`.
- ABI and language hooks: `arm_setup_incoming_varargs`, `arm_promote_prototypes`, `arm_promote_function_mode`, C++ guard/cookie/key-method/class-data hooks, `arm_set_return_address`, `thumb_set_return_address`, `arm_mangle_type`, `arm_can_output_mi_thunk`.
- Vector and register hooks: `arm_vector_mode_supported_p`, `arm_array_mode`, `arm_array_mode_supported_p`, `arm_preferred_simd_mode`, `arm_class_likely_spilled_p`, `arm_small_register_classes_for_mode_p`, `arm_debugger_regno`, `arm_dwarf_register_span`, `arm_vectorize_vec_perm_const`, `arm_autoinc_modes_ok_p`, `arm_emit_coreregs_64bit_shift`, `arm_simd_vect_par_cnst_half`, `arm_simd_check_vect_par_cnst_half_p`.
- Atomics and synchronization: `arm_expand_compare_and_swap`, `arm_split_compare_and_swap`, `arm_split_atomic_op`, `arm_gen_unlikely_cbranch`, `arm_emit_speculation_barrier_function`.
- Memory and constant helpers: `arm_valid_symbolic_address_p`, `arm_validize_comparison`, `arm_gen_setmem`, `vfp3_const_double_for_fract_bits`, `vfp3_const_double_for_bits`, `arm_emit_vector_const`, `arm_emit_fp16_const`, `arm_output_load_gr`.
- Scheduling, fusion, and branch protection: `arm_order_regs_for_local_alloc`, `arm_frame_pointer_required`, `arm_fusion_enabled_p`, `aarch_bti_arch_check`, `aarch_bti_enabled`, `aarch_bti_j_insn_p`, `aarch_pac_insn_p`, `aarch_gen_bti_c`, `aarch_gen_bti_j`, `aarch_fun_is_indirect_return`.
- Target attributes and per-function state: `save_restore_target_globals`, `arm_reset_previous_fndecl`, `arm_valid_target_attribute_tree`, `arm_valid_target_attribute_p`, `arm_option_print`, `arm_can_inline_p`, `arm_relayout_function`, `arm_insert_attributes`.
- Sections and addresses: `arm_asm_elf_flags_numeric`, `arm_function_section`, `arm_elf_section_type_flags`, `arm_coproc_builtin_available`, `arm_coproc_ldc_stc_legitimate_address`, `arm_ldrd_legitimate_address`, `arm_constant_alignment`, `arm_is_constant_pool_ref`.
- Diagnostics and ACLE state queries: `arm_invalid_conversion`, `arm_invalid_unary_op`, `arm_invalid_binary_op`, `arm_q_bit_access`, `arm_ge_bits_access`.
- MVE low-overhead-loop helpers: `arm_invalid_within_doloop`, `arm_target_bb_ok_for_lob`, `arm_mve_get_vctp_lanes`, `arm_get_required_vpr_reg`, `arm_mve_get_loop_vctp`, `arm_mve_impl_predicated_p`, `arm_mve_check_reg_origin_is_num_elems`, `arm_mve_dlstp_check_inc_counter`, `check_dec_insn`.

Important local-only helpers include `thumb_pop`, `thumb_exit`, `thumb_far_jump_used_p`, `is_called_in_ARM_mode`, `thumb1_extra_regs_pushed`, `arm_expand_epilogue_apcs_frame`, `arm_unwind_emit_sequence`, `arm_unwind_emit_set`, `arm_unwind_emit`, `arm_emit_tls_decoration`, `arm_output_addr_const_extra`, `arm_pre_atomic_barrier`, `arm_post_atomic_barrier`, `arm_emit_load_exclusive`, `arm_emit_store_exclusive`, the NEON permutation recognizers, and the `arm_block_set_*` memset helpers.

## Control Flow

Thumb-1 frame code uses `arm_get_frame_offsets()` and `saved_regs_mask` to decide what to push, pop, and annotate for unwinders. `thumb_exit` chooses among direct `pop {pc}`, `bx`, `bxns`, EH-return stack adjustment, and multi-step restore sequences when interworking, backtrace frames, CMSE entry, or preserved return-value registers constrain which low registers can be clobbered. `thumb1_unexpanded_epilogue` emits final assembly-only pop/move sequences that were not expanded as RTL, including special handling for saved high registers and pretend arguments.

`thumb1_expand_prologue` is the main Thumb-1 prologue RTL builder. It rejects interrupt handlers in Thumb-1, emits ARM-to-Thumb interwork stubs when needed, rewiden CMSE entry arguments, handles pretend arguments, creates optional backtrace structures, saves low and high registers, loads the PIC register, sets frame pointers, records stack usage, and emits stack allocation. High-register saving is decomposed through low-register scratch registers because Thumb-1 push/pop cannot directly cover the full register file.

`thumb2_expand_return`, `thumb1_expand_epilogue`, `arm_expand_epilogue_apcs_frame`, and `arm_expand_epilogue` coordinate function returns across Thumb-1, Thumb-2, ARM, APCS frames, VFP saves, pointer authentication, EH returns, stack realignment, CMSE entry cleanup, and interrupt handler variants. The ARM epilogue can restore LR directly into PC when ABI, CMSE, stack alignment, PAC, pretend args, and EH-return constraints allow it; otherwise it restores registers and emits `simple_return_rtx`.

Assembler output paths are mostly direct pattern printers. Switch lowering selects table-byte, table-halfword, or word-vector forms per `ADDR_DIFF_VEC` mode. TLS and PIC UNSPEC address constants are decorated in `arm_output_addr_const_extra`. `arm_print_asm_arch_directives` caches the last target option node and emits `.cpu`, `.arch`, `.fpu`, and `.arch_extension` directives only when function-specific options change.

Unwind output is guarded by `ARM_UNWIND_INFO` and target unwind policy. `arm_unwind_emit` ignores non-frame-related insns, searches CFA notes, and delegates to sequence or SET emitters. Sequence emission assumes prologue-shaped store-multiple RTL and converts dummy saved registers or pushed PC entries into `.pad` directives. SET emission recognizes stack increments, `.save`, `.setfp`, `.movsp`, and PAC stack-value annotations.

Atomic expansion builds LL/SC loops around `ldrex`/`strex` or acquire/release variants. `arm_expand_compare_and_swap` normalizes narrow modes, emits the compare-and-swap pattern, and converts condition-code or Thumb-1 boolean state into the requested boolean result. `arm_split_compare_and_swap` and `arm_split_atomic_op` emit retry loops, unlikely branches, memory barriers, and operation-specific updates for exchange, nand, add/sub, and bitwise operations.

NEON vector permutation control flow first tries cheap constant forms (`vext`, then operand rotation, then `vuzp`, `vzip`, `vrev`, `vtrn`, finally `vtbl`) before falling back. Variable byte permutations mask selector lanes before using VTBL, because GCC vector permutes are modulo indexed and VTBL is not.

`arm_gen_setmem` bounds inline memset to constants of at most 64 bytes. It prefers NEON vector stores when tuning says so, then falls back to unaligned scalar stores or aligned scalar/STRD forms if profitability checks stay below `current_tune->max_insns_inline_memset`.

The MVE tail-predication analysis starts by validating low-overhead-loop shape, locating VCTP instructions, identifying VPR operands from constraints, classifying MVE loads/stores and across-lane operations, and proving whether unpredicated instructions are safe to implicitly predicate by checking input definitions and output uses within the same basic block. The incrementing-counter DLSTP path validates an empty latch, IV decrement of the VCTP operand by the lane count, loop counter increment by one from zero, and a preheader trip-count expression shaped like `(N + lanes - 1) / lanes`.

## State And Invariants

This chunk reads and mutates several global or per-function compiler states:

- `cfun->machine` stores Thumb-1 condition-code tracking, far-jump decisions, LR-save elimination state, CMSE/PAC state, anonymous-args state, per-section call-via labels, and function type.
- `crtl` contributes return RTX, EH-return state, profiling state, leafness, pretend-argument size, and stack frame bookkeeping.
- `current_tune`, `arm_active_target`, `global_options`, `global_options_set`, `target_option_*_node`, and function-specific target nodes drive tuning, instruction availability, assembler directives, inlining decisions, and per-function option switching.
- `fixed_regs`, `call_used_regs`, `global_regs`, `operand_reg_set`, and `reg_alloc_order` are conditionally rewritten for Thumb, VFP/MVE, PIC, APCS, and special APSR bits.
- `last_asm_targ_options` is a GC-rooted cache used to suppress redundant `.arch` and `.fpu` directives.
- `arm_previous_fndecl` caches the last function processed by `arm_set_current_function`.
- Unwind state is split between RTX frame notes, `RTX_FRAME_RELATED_P`, assembler directives, and target unwind policy.
- MVE analysis relies on DF chains, `recog_data`, constraint alternatives, insn UIDs, basic-block ownership, loop header/latch shape, and IV analysis.

Key invariants include:

- Thumb-1 direct pop/return code must not clobber registers that still hold return values or EH-return data.
- Function frame offsets must match the register masks and unwind notes emitted by prologue/epilogue helpers.
- Thumb-1 far-jump decisions become irreversible because LR saving changes stack layout.
- `.arch_extension` output must stay consistent with the active ISA bitmap and soft-float suppression of MVE/MVE-float-related features.
- VFP DWARF register spans must preserve the EABI numbering assumptions and endian layout constraints.
- Atomic split code assumes exclusive load/store mode support is exactly QI, HI, SI, or DI.
- Big-endian vector lane maps must distinguish GCC lane numbering from architectural lane numbering.
- Pure-code functions must be placed in sections carrying `SECTION_ARM_PURECODE`.
- MVE implicit predication is accepted only when stores are absent, unpredicated FP/trapping behavior is safe, across-lane operands are proven zero in inactive lanes, and definitions/uses stay within the accepted loop body shape.

## Dependencies

Internal GCC dependencies are broad:

- RTL APIs and data structures: `rtx`, `rtx_insn`, `emit_insn`, `emit_jump_insn`, `single_set`, `gen_rtx_*`, `plus_constant`, `gen_frame_mem`, `REG_NOTES`, `RTX_FRAME_RELATED_P`, `DF_REG_*`, and basic-block/loop utilities.
- ARM target macros and state: `TARGET_ARM`, `TARGET_THUMB1`, `TARGET_THUMB2`, `TARGET_NEON`, `TARGET_HAVE_MVE`, `TARGET_HAVE_MVE_FLOAT`, `TARGET_BACKTRACE`, `TARGET_INTERWORK`, `TARGET_AAPCS_BASED`, `TARGET_HAVE_LDACQ`, `TARGET_HAVE_LOB`, `TARGET_PURE_CODE`-related flags, register numbers, register classes, ABI function type predicates, and tuning fields.
- Generated machine-description interfaces: many `gen_*` emitters, `CODE_FOR_*`, insn attributes such as `get_attr_conds`, `get_attr_far_jump`, `get_attr_length`, `get_attr_type`, and MVE attributes such as `get_attr_mve_safe_imp_xlane_pred`.
- Assembler/final interfaces: `asm_fprintf`, `output_asm_insn`, section selection APIs, `assemble_*`, `final`, `shorten_branches`, `arm_reorg`, and internal-label generation.
- Middle-end and language hooks: target option nodes, `tree` attributes, C++ ABI hooks, `lang_hooks`, `TREE_TARGET_OPTION`, `DECL_FUNCTION_SPECIFIC_TARGET`, `build_target_option_node`, and optimization nodes.
- Exception/unwind support: target unwind policy, `.fnstart/.fnend/.cantunwind`, exception personality emission, `TARGET2` typeinfo relocation, CFA notes, and PAC unwind annotations.
- Vectorizer hooks and NEON/MVE mode predicates: `VALID_NEON_*`, `VALID_MVE_*`, `vec_perm_indices`, vector mode iteration, and predicate modes.

External contracts include the ARM AAPCS/EABI, ARM C++ ABI, ARM EHABI unwind directives, assembler syntax for ARM/Thumb/Thumb-2, TLS relocation decorations, branch protection instructions, coprocessor instruction address ranges, and MVE low-overhead-loop semantics.

## Risks And Edge Cases

- The chunk starts inside a helper that constructs multi-register push RTL and unwind notes. Whole-function assumptions for that helper require the previous chunk.
- Thumb-1 epilogue code is highly sensitive to register availability. Return values larger than 12 bytes, EH returns, CMSE entry, backtrace frames, interworking, and pretend arguments all alter which low registers may be borrowed.
- `thumb_far_jump_used_p` deliberately uses a conservative function-size heuristic before branch shortening. A wrong decision affects LR saves and cannot be rolled back after stack offsets are committed.
- Assembly output routines and length-attribute helpers must stay synchronized with machine-description patterns. Several comments explicitly warn that changing emitted epilogue or push/pop sequences requires updating pattern lengths.
- Unwind emission assumes very specific prologue RTL shapes. Unexpected SET/PARALLEL forms abort or assert rather than degrade gracefully.
- Function-specific target option switching restores global options and target globals. Missing a transition can produce wrong code or wrong assembler directives for subsequent functions.
- Big-endian vector handling is only partially supported for some NEON permutation paths; several paths return false for big-endian or rely on lane-map helpers.
- Atomic code has subtly different barrier placement for ARMv8 `__sync` operations versus acquire/release LL/SC forms.
- Inline memset profitability depends on current tuning, unaligned-access legality, endian mode, STRD preference, and exact length/alignment. Small changes can affect generated code size and legality.
- In `arm_mve_check_reg_origin_is_num_elems`, the visible null/PLUS guard uses `if (!dividend_op && GET_CODE (SET_SRC (dividend_op)) != PLUS)`, which appears risky because the right side dereferences `dividend_op` when it is null. Whole-file context or later patches may clarify, but the local expression is suspicious.
- In `arm_mve_load_store_insn_p`, `n_operands` is read from `recog_data` before `extract_insn (insn)` repopulates recognition data. If not intentionally relying on previous state, this is fragile.
- The MVE implicit-predication checks intentionally reject many shapes: stores, unsafe across-lane ops, unpredicated trapping FP ops, inputs defined outside the block, loads predicated by a different VPR, nonempty incrementing-counter latches, signed trip-count derivations, and complex copy chains.

## Unresolved Cross-Chunk References

- Lines before 26190 contain the start of the multi-register push helper whose tail appears at this chunk's first line. Its parameters, name, and full preconditions must be recovered from chunk `chunk_6710564e022e_0003`.
- Many helpers called here are defined earlier in `arm.cc`, including frame offset computation, register-save predicates, Thumb work-register discovery, VFP pop/push helpers, PIC loading, stack probing, CMSE function-type helpers, ARM option parsing, and emitted pattern wrappers.
- The decrementing-counter MVE DLSTP validator begins after line 35070 in chunk `chunk_34c0c226f163_0005`; this chunk only contains its shared `check_dec_insn` helper and preceding incrementing-counter path.
- Target hook table registration, macro definitions, and generated machine-description pattern definitions are outside this chunk. Per-file analysis must connect these helpers to `TARGET_*` hook bindings and `.md` patterns.
- Whole-file correctness of branch protection, PAC, BTI, CMSE, and MVE support depends on prologue code and option parsing outside this line range.
- The report does not merge neighboring chunks and does not mark any checklist item complete.


### chunk_34c0c226f163_0005 lines 35071-36121

# Chunk Research: chunk_34c0c226f163_0005

Source: `sources/gcc/gcc/config/arm/arm.cc`
Line range: 35071-36121

## Scope

This chunk covers the tail end of the ARM backend file. It includes the decrementing-counter half of MVE DLSTP loop validation, the common DLSTP loop recognizer, doloop prediction and unroll suppression hooks, the VPT-to-DLSTP transform implementation, CHECKING selftests for generated CPU/FPU data, stack protector and Thumb1 asm-adjust helpers, far branch assembly generation, MVE mode helpers, `_BitInt` target information, noce profitability filtering, TPIDR load assembly output, and the final `gt-arm.h` include.

## APIs And Entry Points

- `arm_mve_dlstp_check_dec_counter(loop *, rtx_insn *, rtx, rtx)` validates decrementing-counter MVE tail-predicated low-overhead loop shapes and returns the loop's `vctp_insn` on success.
- `arm_mve_loop_valid_for_dlstp(loop *)` is the common validator for supported DLSTP loop forms. It finds the loop VCTP, classifies the loop counter by IV step, and dispatches to incrementing or decrementing validators.
- `arm_predict_doloop_p(struct loop *)` implements `TARGET_PREDICT_DOLOOP_P`, predicting whether GIMPLE loops should later become ARM low-overhead loops.
- `arm_loop_unroll_adjust(unsigned, struct loop *)` implements `targetm.loop_unroll_adjust`, returning `0` to block unrolling when an MVE DLSTP transform appears possible.
- `arm_emit_mve_unpredicated_insn_to_seq(rtx_insn *)` emits an unpredicated equivalent of a VPT-predicated MVE instruction into the current RTL sequence.
- `arm_mve_propagate_zero_pred_p(vec<rtx_insn *> *, rtx_insn *, rtx)` tracks whether an instruction's vector result has zeroed tail lanes, used to validate implicit predication.
- `arm_attempt_dlstp_transform(rtx label)` is exported through `arm-protos.h` and called from `thumb2.md`; it rewrites a loop body from explicit VPT-predicated MVE instructions to unpredicated instructions suitable for DLSTP/LETP.
- Under `#if CHECKING_P`, `selftest::arm_test_cpu_arch_data`, `selftest::arm_test_fpu_data`, and `selftest::arm_run_selftests` validate generated architecture, CPU, extension, and FPU ISA-bit tables. `TARGET_RUN_TARGET_SELFTESTS` is rebound to `selftest::arm_run_selftests`.
- `arm_stack_protect_guard(void)` implements `TARGET_STACK_PROTECT_GUARD`.
- `thumb1_md_asm_adjust(...)` is a Thumb1-specific `TARGET_MD_ASM_ADJUST` worker selected elsewhere during target initialization.
- `arm_gen_far_branch(rtx *, int, const char *, const char *)` emits a two-step conditional branch sequence for large functions.
- `arm_mode_base_reg_class(machine_mode)` customizes base register class selection for several MVE memory modes.
- `targetm` is defined as `TARGET_INITIALIZER` after the local target hook macro setup.
- `arm_get_mask_mode(machine_mode)` implements `TARGET_VECTORIZE_GET_MASK_MODE`.
- `arm_bitint_type_info(int, bitint_info *)` implements `TARGET_C_BITINT_TYPE_INFO`.
- `arm_noce_conversion_profitable_p(rtx_insn *, noce_if_info *)` implements `TARGET_NOCE_CONVERSION_PROFITABLE_P`.
- `arm_output_load_tpidr(rtx, bool)` emits assembly for reading the selected TPIDR register.
- `arm_mve_data_mode(scalar_mode, poly_uint64)` maps scalar element mode plus element count to an MVE vector machine mode.

## Control Flow

### Decrementing DLSTP Validation

`arm_mve_dlstp_check_dec_counter` starts with the VCTP operand register extracted from `vctp_insn` and searches for a decrement of the loop condition counter. It first checks `BB_END(loop->latch)` via `check_dec_insn`; if that fails, it searches for a single definition of `condcount` in the loop header with `df_bb_regno_only_def_find`.

The decrement must be a negative `PLUS` constant. Its absolute value drives two accepted cases:

- Decrement by `1`: IV analysis is run on the VCTP register, the VCTP IV step must match the number of VCTP lanes, and `arm_mve_check_reg_origin_is_num_elems` must prove that the iteration count came from the original element count.
- Decrement by the VCTP lane count: either `condcount` and the VCTP register are the same register, or the header must contain a simple copy from `condcount` to the VCTP register.

After counter-shape validation, the function validates loop exit shape. A constant condition must be zero and the header-ending jump condition must be `NE` or `GT`. A register condition requires a preheader with a single predecessor, a preceding compare against zero, and a jump-over condition of `LE`, `GT`, or `EQ`.

### Common DLSTP Loop Recognition

`arm_mve_loop_valid_for_dlstp` first finds the VCTP in `loop->header`, initializes RTL IV analysis, then reads the compare from the instruction before `BB_END(loop->header)`. It classifies compare operands as:

- constant vs register,
- register vs constant, or
- register vs register, in which case both IV steps are analyzed and exactly one operand must have zero step.

The nonconstant operand must be a register loop counter; the other operand must be a register or constant. A positive IV step dispatches to `arm_mve_dlstp_check_inc_counter`; a negative step dispatches to the decrementing helper in this chunk; a zero step rejects the loop.

### Doloop Prediction And Unrolling

`arm_predict_doloop_p` rejects when LOB is unavailable, optimization is disabled, the loop is not innermost, the loop body shape is not accepted by `arm_target_bb_ok_for_lob`, or the GIMPLE loop body contains a nonbuiltin call. It writes detailed dump messages when `TDF_DETAILS` is active.

`arm_loop_unroll_adjust` blocks unrolling only when MVE is enabled, the latch has the simple low-overhead-loop shape, and `arm_mve_loop_valid_for_dlstp` succeeds. Otherwise it preserves the requested unroll count.

### VPT-to-DLSTP Rewrite

`arm_attempt_dlstp_transform` is guarded by `dlstp_enabled`. It resolves the body block from the label's successor, checks loop metadata, validates the loop with `arm_mve_loop_valid_for_dlstp`, extracts the generated VPR predicate register, and uses the VCTP lane count as the returned decrement.

The body is scanned into a fresh sequence:

- labels and basic-block notes are skipped,
- ordinary notes and debug instructions are re-emitted,
- unsupported non-insns abort the transform,
- the VCTP instruction is omitted,
- instructions predicated by the VCTP VPR are checked for zero-lane propagation and emitted through `arm_emit_mve_unpredicated_insn_to_seq`,
- other instructions are rejected if they use the VCTP VPR directly or if they are MVE-predicable but cannot be validated for implicit predication by `arm_mve_impl_predicated_p`,
- accepted nonpredicated instructions are emitted with their original pattern.

On success, the old non-label, non-basic-block-note instructions are deleted, the new sequence is inserted after `BB_END(body)`, `simple_loop_desc(...)->niter_expr` is replaced with the original VCTP element count expression, `noloop_assumptions` is cleared, and the VCTP lane decrement is returned. Any validation failure returns `1`, which means fall back to scalar low-overhead loops.

### Selftests And Late Target Helpers

The CHECKING selftests iterate generated `all_architectures`, `all_cores`, and `all_fpus` data, using bitmap operations to assert extension ordering and FPU feature coverage. The remaining helpers are mostly straight-line target hook logic: stack protector guard selection, Thumb1 asm flag-output rejection, far branch string assembly, base-reg-class selection, mask-mode selection, `_BitInt` limb description, noce sequence recognition, TPIDR output, and vector mode lookup.

## State And Data

- DLSTP validation relies on RTL CFG state (`loop->header`, `loop->latch`, loop preheader), dataflow chains (`df_ref`, `DF_REG_DEF_CHAIN`, `df_bb_regno_only_def_find`), and IV analysis state initialized by `iv_analysis_loop_init`.
- The VPT-to-DLSTP transform mutates RTL instruction streams by building a sequence, deleting original body instructions, inserting the replacement, and updating `simple_loop_desc` fields.
- `props_zero_set` is a local `auto_vec<rtx_insn *>` tracking definitions whose vector tail lanes are known zero. It is accumulated in instruction order during the transform.
- `recog_data` and `insn_data` are used as global recognizer state by `arm_emit_mve_unpredicated_insn_to_seq` and `arm_mve_propagate_zero_pred_p`.
- Target-global flags and variables used here include `TARGET_HAVE_LOB`, `TARGET_HAVE_MVE`, `TARGET_COND_ARITH`, `TARGET_BIG_END`, `optimize`, `dump_file`, `dump_flags`, `dlstp_enabled`, `flag_unsafe_math_optimizations`, `flag_trapping_math`, `reload_completed`, `arm_stack_protector_guard`, and `target_thread_pointer`.
- Selftests operate over generated static tables: `all_architectures`, `all_cores`, `all_fpus`, `isa_num_bits`, and `ISA_ALL_FPU_INTERNAL`.

## Dependencies

Important helpers defined before this chunk include `arm_target_bb_ok_for_lob`, `arm_mve_get_vctp_lanes`, `arm_get_required_vpr_reg_param`, `arm_mve_get_loop_vctp`, `arm_mve_insn_predicated_by`, `arm_mve_load_store_insn_p`, `arm_last_vect_def_insn`, `arm_mve_impl_predicated_p`, `arm_mve_check_reg_origin_is_num_elems`, `arm_mve_dlstp_check_inc_counter`, and `check_dec_insn`.

This chunk also depends on GCC RTL/loop infrastructure: `rtx`, `rtx_insn`, `basic_block`, `loop`, `simple_loop_desc`, `single_set`, `PATTERN`, `SET_SRC`, `SET_DEST`, `XEXP`, `XVECEXP`, `GET_CODE`, `REG_P`, `CONST_INT_P`, `INTVAL`, `JUMP_P`, `INSN_P`, `NONDEBUG_INSN_P`, `FOR_BB_INSNS`, `FOR_BB_INSNS_SAFE`, `FOR_EACH_INSN_USE`, `FOR_EACH_MODE_IN_CLASS`, sequence emit/delete helpers, dataflow helpers, and bitmap/selftest helpers.

External consumers visible from local searches include:

- `thumb2.md`, which calls `arm_attempt_dlstp_transform`.
- `arm.md`, which calls `arm_gen_far_branch` and `arm_output_load_tpidr`.
- `arm.h`, which uses `arm_mode_base_reg_class`.
- MVE builtin code, which uses `arm_mve_data_mode`.
- Target hook macro definitions near the top of `arm.cc`, which bind prediction, unroll, mask-mode, `_BitInt`, stack-protector, and noce hooks to functions in this chunk.

## Risks And Edge Cases

- Several validation paths assume exact RTL shapes. For example, `arm_mve_loop_valid_for_dlstp` calls `XEXP(PATTERN(loop_cond), ...)` after only computing `loop_cond` from the previous nonnote instruction; malformed or unexpected RTL could ICE before returning `NULL`.
- In the decrement lane-count case, `df_bb_regno_only_def_find(loop->header, REGNO(vctp_reg))` is dereferenced through `DF_REF_INSN` without an explicit null check. The intended loop shape may guarantee it, but the local code does not.
- IV analysis calls in the constant/register compare cases do not check the boolean result before reading `cond_counter_iv.step`. The register/register branch checks step shapes later, but still does not directly check both `iv_analyze` return values.
- `arm_mve_check_reg_origin_is_num_elems` is outside this chunk but is central to correctness for unit-step loop counters. Any limitation or bug there directly affects both incrementing and decrementing validators.
- `arm_emit_mve_unpredicated_insn_to_seq` uses a fixed `rtx arr[8]` and a switch that supports one through seven operands. It rejects only by operand count difference, so the recognizer's operand mapping must keep `j` within the expected range.
- The "vuninit" drop path builds `move = gen_rtx_SET(arr[0], recog_data.operand[i])` before assigning `arr[0]` in the same block. This relies on `arr[0]` having already been populated by an earlier operand; otherwise it would use uninitialized local state.
- In `arm_mve_propagate_zero_pred_p`, inactive operand index `0` is not accepted because the check is `inactive_idx > 0`. That may be intentional because constraint `"0"` usually refers to a tied input, but it is a visible boundary condition.
- `arm_attempt_dlstp_transform` deletes and replaces the whole body once validation succeeds. It preserves labels and basic-block notes but re-emits other notes/debug patterns, so correctness depends on sequence emission preserving enough metadata and on the body being the single simple block assumed by earlier low-overhead-loop checks.
- `arm_attempt_dlstp_transform` updates `niter_expr` using `PATTERN(vctp_insn)` after deleting the original `vctp_insn` from the body. The `rtx_insn *` remains available as an object at that point, but this is a delicate lifetime/order dependency.
- In `arm_test_cpu_arch_data`, the CPU loop initializes `target_isa` from `arch->common.isa_bits` even though the preceding architecture loop has ended. If `arch` is at the sentinel, this may be intentional due to surrounding generated table structure or may be a latent selftest bug; it is unresolved within this chunk.
- The noce profitability recognizers are explicitly heuristic. They only accept simple sequences shaped as optional register copies followed by an arithmetic/compare/if-then-else or compare/if-then-else pattern.
- `arm_bitint_type_info` rejects all big-endian targets and uses `SImode` internally for `_BitInt(N > 64)` while reporting `DImode` as the ABI limb mode. Correctness depends on the middle-end honoring that split.

## Unresolved Cross-Chunk References

- The opening comment and the start of `arm_mve_dlstp_check_dec_counter` belong to the previous chunk; this chunk starts in the middle of the comment block.
- The incrementing-counter validator `arm_mve_dlstp_check_inc_counter` is called here but defined before the range.
- The implicit predication analysis called by `arm_attempt_dlstp_transform` is mostly defined before the range; this chunk only includes zero-lane propagation and the final transform loop.
- Hook macro setup for several functions in this chunk appears earlier in `arm.cc`; only `TARGET_RUN_TARGET_SELFTESTS`, `TARGET_DOCUMENTATION_NAME`, and `targetm` are locally visible here.
- Machine description call sites for `arm_attempt_dlstp_transform`, `arm_gen_far_branch`, and `arm_output_load_tpidr` are outside this file range.
- Generated declarations and garbage-collection metadata are supplied by the final `#include "gt-arm.h"`, whose contents are generated outside this source chunk.

