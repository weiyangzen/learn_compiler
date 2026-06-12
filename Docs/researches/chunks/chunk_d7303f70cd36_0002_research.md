# Chunk Research: chunk_d7303f70cd36_0002

Source path: `sources/gcc/gcc/config/mips/mips.cc`  
Line range: 8474-16530

## Scope Summary

This chunk is a large middle slice of the GCC MIPS backend implementation. It starts at the block move expander and runs through the beginning of the MIPS builtin description table. The range covers target RTL expansion helpers, assembler operand and directive output, section and debug hooks, frame layout/prologue/epilogue generation, register-class and reload hooks, vector/libfunc support, branch and atomic LL/SC output, division output, scheduler hooks, prefetch cookies, and builtin declaration macros plus the first part of the builtin table.

Most APIs here are target hooks or helpers called by machine-description patterns in `mips.md` and related MIPS backend files. The code is stateful: it reads target feature macros, current-function state in `cfun->machine`, RTL global state, assembler output state, and scheduling DFA state.

## APIs And Major Functions

### Block Moves, Cache Sync, Atomics, And Bitfield Access

- `mips_block_move_straight`, `mips_adjust_block_mem`, `mips_block_move_loop`, and `mips_expand_block_move` implement constant-size `cpymemsi` expansion. Small copies are emitted inline, larger optimized copies use a loop, and unsupported MIPSr6 unaligned cases return false.
- `mips_expand_synci_loop` emits a runtime loop of `synci` instructions over an address range, using `rdhwr` to get the sync-cache step and skipping the loop when the range or step is zero.
- `mips_expand_atomic_qihi` lowers QI/HI atomics to containing SImode atomics by aligning the address down, calculating endian-sensitive shifts and masks, calling a supplied generator, then extracting the result if needed.
- `mips_get_unaligned_mem`, `mips_expand_ext_as_unaligned_load`, and `mips_expand_ins_as_unaligned_store` implement LWL/LWR/LDL/LDR and SWL/SWR/SDL/SDR expansion for byte-aligned but insufficiently aligned 32-bit and 64-bit fields.
- `mips_mem_fits_mode_p`, `mips_use_ins_ext_p`, `mask_low_and_shift_p`, `mask_low_and_shift_len`, and `and_operands_ok` are predicate helpers for machine-description constraints and combine patterns.

### Relocations And Operand Printing

- `mips_split_addresses_p` and `mips_init_relocs` initialize relocation policy arrays: `mips_split_p`, `mips_split_hi_p`, `mips_use_pcrel_pool_p`, `mips_hi_relocs`, and `mips_lo_relocs`.
- `mips_print_operand_reloc` prints high or low relocation wrappers for symbolic operands after classifying the expression.
- `mips_push_asm_switch`, `mips_pop_asm_switch`, and punctuation handling manage nested `.set noreorder`, `.set noat`, and `.set nomacro` blocks.
- `mips_init_print_operand_punct`, `mips_print_int_branch_condition`, `mips_print_float_branch_condition`, `mips_print_operand_punct_valid_p`, `mips_print_operand`, and `mips_print_operand_address` implement GCC's MIPS-specific `PRINT_OPERAND` and address formatting codes.

### Sections, Debug, And Assembly Declarations

- `mips_encode_section_info` marks function `SYMBOL_REF`s as long-call symbols when attributes or target options require it.
- `mips_select_rtx_section`, `mips_in_small_data_p`, and `mips_use_anchors_for_symbol_p` choose small-data sections and avoid anchors for GP-relative and PC-relative symbols.
- `mips_debugger_offset`, `mips_output_external`, `mips_output_filename`, `mips_output_dwarf_dtprel`, `mips_dwarf_register_span`, and `mips_dwarf_frame_reg_mode` implement debug and assembly output hooks.
- `mips_output_ascii`, `mips_output_tls_reloc_directive`, `mips_declare_object`, `mips_declare_common_object`, `mips_output_aligned_decl_common`, `mips_declare_object_name`, `mips_finish_declare_object`, and `mips_set_text_contents_type` emit target-specific object, common, TLS, text marker, and string directives.
- `mips_mdebug_abi_name`, `mips_file_start`, and `mips_code_end` emit ABI/module metadata at file start and finish MIPS16 helper stubs at file end.

### Frame, GP, Prologue, And Epilogue Handling

- `mips_set_frame_expr`, `mips_frame_set`, and `mips_add_cfa_restore` attach frame-related RTL and CFA notes.
- MIPS16e SAVE/RESTORE helpers include register range tables, `mips16e_find_first_register`, `mips16e_mask_registers`, `mips16e_collect_propagate_value`, `mips16e_collect_argument_save_p`, `mips16e_collect_argument_saves`, `mips16e_save_restore_reg`, `mips16e_build_save_restore`, `mips16e_save_restore_pattern_p`, `mips16e_add_register_range`, and `mips16e_output_save_restore`.
- GP analysis uses `mips16_cfun_returns_in_fpr_p`, `mips_find_gp_ref`, `mips_insn_has_inflexible_gp_ref_p`, `mips_cfun_has_inflexible_gp_ref_p`, `mips_insn_has_flexible_gp_ref_p`, `mips_cfun_has_flexible_gp_ref_p`, `mips_global_pointer`, and `mips_must_initialize_gp_p`.
- Register-save decisions use `mips_interrupt_extra_call_saved_reg_p`, `mips_cfun_call_saved_reg_p`, `mips_cfun_might_clobber_call_saved_reg_p`, and `mips_save_reg_p`.
- `mips_compute_frame_info` is the central frame layout routine. It calculates outgoing args, `$gp` save area, local area, saved GPR/FPR/accumulator/COP0 regions, varargs area, total frame size, and save offsets.
- Stack/frame hooks include `mips_current_loadgp_style`, `mips_frame_pointer_required`, `mips_can_eliminate`, `mips_initial_elimination_offset`, `mips_extra_live_on_entry`, `mips_return_addr`, `mips_set_return_address`, `mips_cfun_has_cprestore_slot_p`, `mips_get_cprestore_base_and_offset`, `mips_cprestore_address_p`, `mips_cprestore_slot`, `mips_save_gp_to_cprestore_slot`, and `mips_restore_gp_from_cprestore_slot`.
- Save/restore emitters include `mips_save_restore_reg`, `mips_for_each_saved_acc`, `mips_save_reg`, `umips_build_save_restore`, `mips_for_each_saved_gpr_and_fpr`, `mips_direct_save_slot_move_p`, and `mips_emit_save_slot_move`.
- Function output and stack probing are handled by `mips_output_cplocal`, `mips_output_function_prologue`, `mips_output_function_epilogue`, `mips_frame_barrier`, `mips_emit_loadgp`, `mips_emit_probe_stack_range`, `mips_output_probe_stack_range`, and `mips_refers_to_kernel_reg_p`.
- `mips_expand_prologue`, `mips_expand_epilogue`, `mips_epilogue_emit_cfa_restores`, `mips_epilogue_set_cfa`, `mips_restore_reg`, `mips_deallocate_stack`, `mips_expand_before_return`, and `mips_can_use_return_insn` generate the actual RTL prologue/epilogue and return sequences, including special interrupt-handler flows.

### Register Classes, Modes, Reload, And Vector Hooks

- `mips_hard_regno_mode_ok_uncached`, `mips_hard_regno_mode_ok`, `mips_hard_regno_rename_ok`, `mips_hard_regno_scratch_ok`, `mips_hard_regno_call_part_clobbered`, `mips_hard_regno_nregs`, `mips_class_max_nregs`, `mips_can_change_mode_class`, `mips_small_register_classes_for_mode_p`, `mips_mode_ok_for_mov_fmt_p`, and `mips_modes_tieable_p` define hard-register and mode compatibility.
- Reload and movement cost hooks include `mips_preferred_reload_class`, `mips_canonicalize_move_class`, `mips_move_to_gpr_cost`, `mips_move_from_gpr_cost`, `mips_register_move_cost`, `mips_register_priority`, `mips_memory_move_cost`, `mips_secondary_memory_needed`, `mips_secondary_reload_class`, and `mips_mode_rep_extended`.
- Mode/vector hooks include `mips_valid_pointer_mode`, `mips_vector_mode_supported_p`, `mips_scalar_mode_supported_p`, `mips_preferred_simd_mode`, `mips_autovectorize_vector_modes`, and `mips_init_libfuncs`.

### Branches, Atomic Output, Division, And Scheduling

- Label and branch output helpers include `mips_process_load_label`, `mips_load_label_num_insns`, `mips_output_load_label`, `mips_adjust_insn_length`, `mips_output_jump`, `mips_output_conditional_branch`, `mips_output_equal_conditional_branch`, and `mips_output_order_conditional_branch`.
- LL/SC and sync helpers include `mips_start_ll_sc_sync_block`, `mips_end_ll_sc_sync_block`, `mips_output_sync`, `mips_sync_insn1_template`, `mips_sync_insn2_template`, `mips_get_sync_operand`, `mips_process_sync_loop`, `mips_output_sync_loop`, and `mips_sync_loop_insns`.
- Arithmetic and bypass helpers include `mips_output_division`, `mips_msa_output_division`, `mips_msa_output_shift_immediate`, `mips_fmadd_bypass`, `mips_linked_madd_p`, and `mips_store_data_bypass_p`.
- Scheduler hooks and tuning helpers include the `mips_ls2` scheduler state, `mips_adjust_cost`, `mips_issue_rate`, `mips_ls2_init_dfa_post_cycle_insn`, `mips_init_dfa_post_cycle_insn`, `mips_ls2_dfa_post_advance_cycle`, `mips_dfa_post_advance_cycle`, `mips_multipass_dfa_lookahead`, ready-queue helpers, MACC-chain helpers, VR4130 helpers, 74K AGEN helpers, `mips_sched_init`, `mips_sched_reorder`, `mips_sched_reorder2`, `mips_ls2_variable_issue`, and `mips_variable_issue`.
- `mips_prefetch_cookie` and `mips_loongson_ext2_prefetch_cookie` map GCC prefetch locality/write operands to MIPS prefetch hint operands.

### Builtin Declaration Region

The tail of this chunk starts the builtin infrastructure:

- Availability bit flags and `AVAIL_*` macros define target-feature predicates for builtin availability.
- `struct mips_builtin_description` records instruction code, FP comparison condition, exported builtin name, expansion kind, function type, availability predicate, and purity.
- `MIPS_BUILTIN`, `DIRECT_BUILTIN`, `DIRECT_BUILTIN_PURE`, comparison macros, DSP/Loongson/MSA/MIPSr6 builtin macros, and many `CODE_FOR_*` remappings prepare the `mips_builtins[]` table.
- The visible part of `mips_builtins[]` begins with FCSR, paired-single, MIPS-3D, DSP, DSPR2, Loongson, cache, and the first MSA entries. The table continues after this chunk.

## Control Flow

Block-copy expansion first rejects nonconstant lengths and unsupported unaligned MIPSr6 copies. It then emits straight-line moves for small copies or a counted loop when optimizing. Straight-line moves choose chunk width from ISA unaligned access support, LWL/LWR availability, and source/destination alignment, then loads all chunks into temporaries before storing them.

Unaligned load/store expansion validates bit width and byte alignment, rejects naturally aligned fields, derives left/right byte references based on endianness, and emits paired left/right instructions. The 64-bit destination case for 32-bit extraction uses an SImode temporary before sign or zero extension.

Relocation initialization is a target-option decision tree. It selects split forms and relocation strings from ABI, explicit-relocs, PIC, MIPS16 PC-relative loads, NewABI, XGOT, TLS, and GP-relative settings. Operand printing then relies on those arrays being initialized.

Frame computation is mostly linear but has many feature branches. It initializes interrupt-handler metadata, computes outgoing argument and cprestore areas, chooses a function-local GP register, accumulates save masks for GPR/FPR/accumulator/COP0 state, optionally expands MIPS16e save masks, applies old-ABI frame-header optimization when all restrictions hold, and derives offsets relative to the final frame.

Prologue expansion commits to GP initialization when existing insns need it, probes stack pages if requested, allocates enough stack to reach save slots, emits special interrupt prologue code when needed, saves registers, allocates the remainder of the frame, sets the hard frame pointer, emits loadgp/cprestore setup, updates interrupt status late in the sequence, and blocks scheduling before profiling.

Epilogue expansion mirrors the frame split: optionally returns directly, handles MIPS16 FPR return helpers, deallocates part of the frame, restores saved registers, restores COP0 state for interrupt handlers, handles `jraddiusp` opportunities, applies EH return stack adjustment, emits return/eret/deret, and inserts interrupt-disable instructions before the first kernel-register use when interrupts were re-enabled.

Branch output uses instruction length to choose between a direct conditional branch and a long-branch sequence. Long conditional branches emit an inverted branch to a local label, handle delay-slot ownership, then jump to the real target either directly, through absolute branch forms, or by loading the label into `$at`.

LL/SC output is generated twice from the same builder: once to print the assembly and once to count instructions. `mips_process_sync_loop` constructs a multi-insn sequence with optional release/acquire barriers, LL/LLD, compare-and-exit checks, value computation through attribute-selected templates, SC/SCD retry branch, optional result update, and labels.

Scheduler control flow is driven by target tuning. The ready queue can be reordered for MACC chains before reload, VR4130 alignment behavior after reload, and 74K load/store grouping. Loongson 2E/2F scheduling keeps round-robin ALU/FALU dispatch state in `mips_ls2`.

The builtin section has preprocessor and macro expansion flow rather than runtime control flow. Availability predicates combine compile-time target flags into bitmasks used later by builtin initialization and expansion code outside this chunk.

## State And Invariants

- `cfun->machine->frame` is the primary frame-layout state. Its masks, save offsets, total size, hard-frame-pointer offset, cprestore size, and special interrupt counts are populated by `mips_compute_frame_info` and consumed throughout prologue/epilogue and printing code.
- `cfun->machine->global_pointer`, `must_initialize_gp_p`, and `must_restore_gp_when_clobbered_p` control ghost GP moves, cprestore slot setup, loadgp expansion, and later reorganization.
- `mips_hi_relocs`, `mips_lo_relocs`, `mips_split_p`, `mips_split_hi_p`, and `mips_use_pcrel_pool_p` are global relocation policy tables reset by `mips_init_relocs`.
- `mips_noreorder`, `mips_noat`, and `mips_nomacro` keep nesting counts for assembler `.set` switches. Operand punctuation can mutate these states during final output.
- `mips_branch_likely` affects branch and sync-loop output, especially delayed slots and R10000 LL/SC errata workarounds.
- `mips_epilogue` stores pending CFA restores and current CFA base/offset while epilogue RTL is emitted.
- `mips_gnu_local_gp` caches the `__gnu_local_gp` symbol used by absolute GP loading.
- `mips_ls2`, `mips_macc_chains_last_hilo`, `vr4130_last_insn`, and `mips_last_74k_agen_insn` are scheduler state variables that persist across hook calls within a scheduling pass.
- `speculation_barrier_libfunc` is initialized in `mips_init_libfuncs`; many other libfunc names are installed conditionally for VR4120 and MIPS16 hard-float support.
- The MIPS16e SAVE/RESTORE invariant is that saving any member of the `$s2..$s8` or `$a0..$a3` ranges requires saving all later registers in that encoded range. `mips16e_mask_registers` enforces this for frame masks and pattern validation checks it.
- Frame-related save instructions must be annotated accurately for unwinding. Helpers use `RTX_FRAME_RELATED_P`, `REG_FRAME_RELATED_EXPR`, `REG_CFA_RESTORE`, and `REG_CFA_DEF_CFA` notes to maintain debugger/unwinder state.
- Register mode predicates assume ABI-specific FPR pairing, FPXX/FP64A restrictions, MSA register width, HI/LO pairing behavior, and accumulator register layout.

## Dependencies

This chunk depends heavily on definitions outside the requested range:

- Target feature macros and globals such as `TARGET_MIPS16`, `TARGET_MICROMIPS`, `TARGET_EXPLICIT_RELOCS`, `TARGET_NEWABI`, `TARGET_ABICALLS`, `TARGET_FLOATXX`, `TARGET_MSA`, `mips_abi`, `mips_isa_rev`, `mips_tune`, `mips_arch_info`, and many processor tuning predicates are defined or initialized elsewhere.
- RTL constructors and emitters such as `emit_insn`, `emit_jump_insn`, `gen_*` pattern functions, `gen_rtx_*`, `mips_emit_move`, `mips_emit_binary`, `mips_force_binary`, `mips_add_offset`, `mips_subword`, and `mips_multi_*` are either generated from `.md` files or defined earlier in `mips.cc`.
- ABI, register, and frame constants such as `GP_REG_FIRST`, `FP_REG_FIRST`, `RETURN_ADDR_REGNUM`, `PIC_OFFSET_TABLE_REGNUM`, `MIPS_MAX_FIRST_STACK_STEP`, `MIPS_GP_SAVE_AREA_SIZE`, `REG_PARM_STACK_SPACE`, and `MAX_FPRS_PER_FMT` are declared in headers or earlier target code.
- Symbol classification and address helpers from earlier chunks, including `mips_classify_symbolic_expression`, `mips_classify_address`, `mips_strip_unspec_address`, `mips_small_data_pattern_p`, `mips_dangerous_for_la25_p`, and `mips_split_plus`, are used extensively.
- GCC core state such as `cfun`, `crtl`, `current_function_decl`, `reload_completed`, `epilogue_completed`, `frame_pointer_needed`, `flag_pic`, `flag_stack_check`, `flag_stack_clash_protection`, `asm_out_file`, `final_sequence`, and `df_regs_ever_live_p` drives decisions.
- Machine-description attributes such as `get_attr_type`, `get_attr_got`, `get_attr_length`, `get_attr_hazard`, `get_attr_sync_*`, `get_attr_vr4130_class`, and `get_attr_may_clobber_hilo` are generated from MIPS `.md` files.
- The builtin table relies on enums and type descriptors such as `enum mips_builtin_type`, `enum mips_function_type`, `enum mips_fp_condition`, `MIPS_FP_CONDITIONS`, and many `CODE_FOR_*` values defined in generated or earlier files.

## Risks And Edge Cases

- The line range starts at a function boundary but ends inside the very large `mips_builtins[]` initializer. The builtin table is incomplete in this chunk.
- Many helpers assume frame information has already been computed. Comments around `mips_compute_frame_info` describe a known race risk where GP analysis may recognize predicates that need cprestore offsets before the full frame is initialized.
- GP handling is deliberately deferred through ghost moves. Incorrectly setting `must_initialize_gp_p` or splitting ghost instructions too early or too late can break long branches, cprestore reloads, or call-clobbered GP behavior.
- Interrupt handler prologues and epilogues manipulate COP0 Status/EPC, kernel registers, shadow register sets, and interrupt masks. Scheduling or CFA mistakes in this area can be correctness-critical and hard to test.
- MIPS16 and MIPS16e paths have several architectural gaps: MIPS16 stack probing is rejected, MIPS16 cannot directly restore `$31` in one path, and SAVE/RESTORE encoding constraints force extra registers to be saved.
- Unaligned access expansion depends on ISA support, endian layout, and memory alignment metadata. Wrong `MEM_ALIGN` or `MEM_SIZE` handling can select invalid LWL/LWR or store sequences.
- Operand punctuation has side effects on assembler state. Missing a matching punctuation code or leaving a `.set` nesting level unbalanced would corrupt subsequent assembly output.
- Long branch output manually consumes or deletes delay-slot instructions from `final_sequence`; mistakes can duplicate, drop, or execute delay-slot code on the wrong path.
- Atomic LL/SC output reuses `$at` and explicitly opens `.set noat`, `.set noreorder`, and `.set nomacro` blocks. It also varies barriers by memory model and CPU errata. Incorrect branch-likely handling can break atomic result computation.
- Register-mode hooks encode subtle ABI restrictions: FPXX odd FPR clobbering, FP64A odd single-precision denial, MSA partial clobbers, HI/LO pairing, and big-endian paired FPR DWARF ordering.
- Scheduler helpers are tuning-specific and stateful across issued instructions. Mis-updating `mips_ls2`, `vr4130_last_insn`, or `mips_last_74k_agen_insn` changes generated schedule quality and may violate DFA assumptions.
- `mips_fmadd_bypass` appears to assign `REG_P(...)` boolean results to `dst_reg` and `src_reg`, then compares them. If intentional, it only distinguishes register/non-register operands; if it meant register numbers, that is a suspicious local detail worth checking against surrounding scheduler use.

## Unresolved Cross-Chunk References

- The functions that call many public helpers in this range are mostly outside this chunk: machine-description expanders/output templates, target hook registration, builtin initialization/expansion, and reorg passes appear before or after this slice.
- `mips_emit_move`, `mips_emit_save_slot_move` dependencies, symbol/address classification helpers, argument handling, call expansion, MIPS16 stub construction, and many constants are defined before line 8474.
- The end of the builtin table and the code that initializes, looks up, and expands builtins start after line 16530.
- Later reorganization code decides whether ghost GP instructions must be expanded for long branches; this is referenced by comments here but implemented after this chunk.
- Later final-prescan/postscan hooks interact with operand punctuation and assembler switch state; they are outside this range.
- Later microMIPS save/restore, load-store pair, trampoline, vector permutation, sanitizer, and target hook registration code consumes register, vector, scheduler, and builtin state established or described here.
