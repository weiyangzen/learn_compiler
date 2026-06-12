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
