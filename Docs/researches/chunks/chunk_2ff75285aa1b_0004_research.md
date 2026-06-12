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
