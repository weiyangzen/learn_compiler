# Research: sources/gcc/gcc/config/sh/sh.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4942336bf44f_0001: lines 1-8495
- chunk_e158dc570be1_0002: lines 8496-12692

## Synthesized Findings

### chunk_4942336bf44f_0001 lines 1-8495

# Chunk Research: chunk_4942336bf44f_0001

Source: `sources/gcc/gcc/config/sh/sh.cc`
Line range: 1-8495

## Scope

This chunk covers the first major portion of the GCC Renesas/SuperH SH backend implementation. It includes target hook registration, option normalization, assembly operand printing, PIC/TLS move preparation, comparison and branch expansion, cost modeling, shift sequence generation, constant-pool placement, machine-dependent reorganization, prologue/epilogue generation, varargs and ABI argument handling, register elimination offsets, fixed-register range parsing, deferred attribute insertion, and the start of target-specific attribute validators.

The chunk ends inside `sh2a_handle_function_vector_handler_attribute`, after the range check begins for values greater than 255. The rest of that validator and additional attribute helpers continue in the next chunk.

## APIs and Entry Points

- Global target state and register metadata:
  - `code_for_indirect_jump_scratch`, `current_function_interrupt`, `sh_deferred_function_attributes`, `sh_deferred_function_attributes_tail`, `sh_cpu`, scheduler pressure arrays, `unspec_bbr_uid`, `regno_reg_class`, `sh_register_names`, `sh_additional_register_names`, and `assembler_dialect`.
  - These are shared backend state and are read or mutated by later hooks and MD expanders.
- Target hook wiring:
  - `TARGET_OPTION_OVERRIDE`, `TARGET_OVERRIDE_OPTIONS_AFTER_CHANGE`, `TARGET_PRINT_OPERAND`, `TARGET_PRINT_OPERAND_ADDRESS`, `TARGET_ASM_OUTPUT_ADDR_CONST_EXTRA`, `TARGET_ASM_FUNCTION_EPILOGUE`, `TARGET_ASM_OUTPUT_MI_THUNK`, `TARGET_ASM_FILE_START`, `TARGET_ASM_INTEGER`, scheduler hooks, address hooks, builtin hooks, calling-convention hooks, mode-switch hooks, LRA/reload hooks, constant hooks, hard-register hooks, and others are bound to local `sh_*` functions.
  - `struct gcc_target targetm = TARGET_INITIALIZER` materializes those hook assignments.
- Attribute table:
  - `sh_attribute_table` registers `interrupt_handler`, `sp_switch`, `trap_exit`, `renesas`, `trapa_handler`, `nosave_low_regs`, `resbank`, and `function_vector`.
  - Implemented validators in this chunk include `sh_handle_resbank_handler_attribute`, `sh_handle_interrupt_handler_attribute`, and the beginning of `sh2a_handle_function_vector_handler_attribute`.
- Option and pass setup:
  - `selected_atomic_model()` exposes the parsed atomic model.
  - `parse_validate_atomic_model_option()` parses `-matomic-model=` tokens, validates target compatibility, `strict`, and `gbr-offset=`.
  - `register_sh_passes()` registers SH-specific T-bit combine and `sett`/`clrt` optimization RTL passes.
  - `sh_option_override()` selects CPU/assembler dialect, normalizes options, chooses division strategy, enables/disables scheduling and unwind-related settings, parses fixed-register ranges, selects atomic model, and registers passes.
  - `sh_override_options_after_change()` adjusts loop/jump/function alignment defaults and relax-linker constraints.
- Assembly output:
  - `sh_print_operand_address()`, `sh_print_operand()`, `sh_print_operand_punct_valid_p()`, and `sh_asm_output_addr_const_extra()` print SH addressing forms, operand modifiers, PIC/TLS suffixes, function descriptor relocations, and special UNSPEC address constants.
  - `sh_file_start()` emits section setup and `.little`.
  - `sh_assemble_integer()` emits FDPIC function descriptors for function pointers.
  - `final_prescan_insn()` emits optional instruction-size comments and `.uses` relaxation pseudo-ops.
  - `output_jump_label_table()` dumps final accumulated jump labels.
- RTL expanders and helpers:
  - `prepare_move_operands()` rewrites moves for PIC, TLS, memory-vs-memory moves, LRA R0 pressure cases, and section-local offset constraints.
  - `sh_canonicalize_comparison()` canonicalizes integer comparisons for combine and cbranch expansion.
  - `prepare_cbranch_operands()`, `expand_cbranchsi4()`, `expand_cbranchdi4()`, `sh_emit_scc_to_t()`, `sh_emit_compare_and_branch()`, and `sh_emit_compare_and_set()` build T-register comparisons, branches, and setcc forms.
  - `output_movedouble()`, `output_far_jump()`, `output_branch()`, `output_branchy_insn()`, and `output_ieee_ccmpeq()` produce assembly templates for multiword moves and branches.
  - Shift and bitfield helpers include `sh_ashlsi_clobbers_t_reg_p()`, `sh_lshrsi_clobbers_t_reg_p()`, `sh_dynamicalize_shift_p()`, `gen_shifty_op()`, `gen_shifty_hi_op()`, `expand_ashiftrt()`, `shl_and_kind()`, `shl_and_length()`, `shl_and_scr_length()`, `gen_shl_and()`, `shl_sext_kind()`, and related sign-extract generation helpers.
- Cost and legality hooks:
  - `sh_legitimate_combined_insn()` rejects specific combine forms that interfere with later SH2A extension optimization.
  - `sh_fixed_condition_code_regs()` declares T as the fixed condition register.
  - `sh_cbranch_distance()` estimates conditional branch distance without CFG reliance.
  - `sh_rtx_costs()`, `sh_address_cost()`, `mov_insn_size()`, `sh_max_mov_insn_displacement()`, `mov_insn_alignment_mask()`, `sh_disp_addr_displacement()`, `shiftcosts()`, `and_xor_ior_costs()`, `addsubcosts()`, and `multcosts()` model instruction costs and addressing costs.
- Machine-dependent reorganization:
  - Constant-pool APIs: `add_constant()`, `dump_table()`, `broken_move()`, `mova_p()`, `fixup_mova()`, `untangle_mova()`, and `find_barrier()`.
  - Branch and delay-slot APIs: `sfunc_uses_reg()`, `noncall_uses_reg()`, `regs_used()`, `gen_block_redirect()`, `gen_far_branch()`, `get_dest_uid()`, `split_branches()`, `sh_loop_align()`, and `sh_reorg()`.
- Stack frame and ABI:
  - `output_stack_adjust()`, `emit_frame_insn()`, `push()`, `pop()`, `push_regs()`, `calc_live_regs()`, `rounded_frame_size()`, `sh_expand_prologue()`, `sh_expand_epilogue()`, `sh_set_return_address()`, and `initial_elimination_offset()` define frame construction, register save/restore, interrupt handler save policy, and register elimination offsets.
  - `sh_builtin_saveregs()`, `sh_build_builtin_va_list()`, `sh_va_start()`, `find_sole_member()`, and `sh_gimplify_va_arg_expr()` implement SH varargs support.
  - `sh_dwarf_register_span()`, `sh_promote_function_mode()`, `sh_promote_prototypes()`, `sh_pass_by_reference()`, `sh_callee_copies()`, `get_sh_arg_class()`, `sh_round_reg()`, `sh_pass_in_reg_p()`, `sh_arg_partial_bytes()`, `sh_function_arg()`, `sh_function_arg_advance()`, `sh_struct_value_rtx()`, `sh_function_value()`, `sh_libcall_value()`, `sh_function_value_regno_p()`, `sh_return_in_memory()`, `sh_setup_incoming_varargs()`, `sh_strict_argument_naming()`, and `sh_pretend_outgoing_varargs_named()` implement calling convention decisions.
- User-facing option helper:
  - `sh_fix_range()` parses `-mfixed-range=` and marks `fixed_regs`.
  - `sh_insert_attributes()` applies deferred pragma attributes to function declarations and enforces interrupt-attribute requirements for related attributes.

## Control Flow

- Target initialization begins through `sh_option_override()`. It calls `SUBTARGET_OVERRIDE_OPTIONS`, picks `sh_cpu`, sets `assembler_dialect`, coerces unsupported user-mode settings, chooses division helpers, adjusts default branch cost and SH4 zero-displacement branch behavior, normalizes FDPIC/PIC, prunes invalid register names, conditionally disables sched1, enforces unwind constraints, adjusts FPU math instruction flags, applies `-mfixed-range`, sets strict volatile bitfield defaults, calls `sh_override_options_after_change()`, parses the atomic model, and registers SH-specific passes.
- Move expansion runs through `prepare_move_operands()`. It first handles PIC symbolic constants, then avoids illegal memory-to-memory or problematic R0 memory forms before reload, then expands TLS models for pointer modes, then handles section-offset restrictions. TLS expansion can emit GOT setup, calls to TLS helper patterns, GBR loads, and add instructions.
- Comparison expansion uses a canonicalization pipeline. Constants are moved to the right side where possible, comparison codes are adjusted to fit immediate and T-register instruction forms, operands are forced to registers as required, and SI/DI branches are lowered into one or multiple T-register comparisons plus branch instructions. DI comparisons split high and low words and attempt to distribute branch probabilities.
- Assembly output is driven by operand modifier dispatch in `sh_print_operand()`. Many modifiers depend on current output state such as `final_sequence`, `current_output_insn`, `current_function_decl`, `flag_verbose_asm`, endian offsets, FPU mode, and interrupt attributes.
- The machine-dependent reorg pass `sh_reorg()` is the central late RTL control-flow pass:
  - It optionally splits insns when not optimizing.
  - Under linker relaxation, it scans call and special-function call sites to connect register loads and call users via `REG_LABEL_OPERAND`.
  - It fixes address-difference vectors on SH2.
  - It shortens branches if optimizing.
  - It scans for constants and out-of-range `mova` instructions, finds or creates nearby barriers, rewrites broken moves to constant-table loads, and emits literal pools.
  - It releases pool allocator state, clears per-insn modes, splits out-of-range branches and installs branch-redirection blockers, inserts dummy uses for sfunc address registers before delayed-branch scheduling, and updates `mdep_reorg_phase`.
- Constant-pool placement uses a forward scan in `find_barrier()`. It tracks HI/SI range budgets, alignment effects, existing barriers, jump tables, GOT sequences, exception landing-pad risk, and active `mova` windows. If no suitable barrier exists, it emits a branch-around label/barrier sequence.
- Prologue generation (`sh_expand_prologue()`) handles pretend args, varargs register pushes, optional interrupt stack switching, live-register calculation, FPSCR/SZ mode toggles, register pushes, PIC register initialization, local frame allocation, frame-pointer setup, and scheduling barriers for profiling/unwind safety.
- Epilogue generation (`sh_expand_epilogue()`) mirrors the frame teardown with scheduling barriers, frame or stack adjustment, PR/banked/FPU register pops, interrupt/resbank special cases, EH return stack adjustment, optional stack switch restoration, and final uses to keep PR restoration live.
- Varargs flow diverges by target ABI. Older/Hitachi/Renesas cases delegate to standard pointer-style `va_list`; SH2E/SH4 non-Renesas builds a five-field record and routes `va_arg` through FP register save areas, integer register save areas, or stack fallback.

## State and Data Structures

- Global target state:
  - `sh_cpu` and `assembler_dialect` are selected once from target flags.
  - `current_function_interrupt` is set during prologue expansion and reused by stack adjustment and return printing.
  - `selected_atomic_model_` stores parsed atomic model details including type, user-visible name, C preprocessor name, strictness, and TCB GBR offset.
  - `sh_deferred_function_attributes` and tail pointer implement deferred pragma attribute insertion.
- Scheduler pressure state:
  - `regmode_weight`, `curr_regmode_pressure`, `r0_life_regions`, `skip_cycles`, and `cached_can_issue_more` are declared in this chunk and connected to scheduler hooks, but most hook bodies are after this chunk.
- Register classes and names:
  - `regno_reg_class` maps each hard register to the smallest register class.
  - `sh_register_names` and `sh_additional_register_names` are pruned for invalid registers in `sh_option_override()`.
- Constant-pool state:
  - `pool_node` stores the constant `value`, emitted `label`, list of window-end labels, mode, and whether the entry is part of a post-increment sequence.
  - `pool_vector`, `pool_size`, `pool_window_label`, and `pool_window_last` hold a pending literal table.
  - `label_ref_list_d_pool` allocates linked-list nodes for label window references and is released at the end of `sh_reorg()`.
- Branch reorg state:
  - `unspec_bbr_uid` produces unique IDs for branch-redirection blocking UNSPECs.
  - `mdep_reorg_phase` tracks the late reorg phase for other backend logic.
  - `far_branch` records shared far-branch trampolines by destination UID.
- Stack and ABI state:
  - `calc_live_regs()` uses DF liveness, call-used/fixed/global register tables, current attributes, `target_flags`, `crtl`, and `cfun` to produce a `HARD_REG_SET` and byte count.
  - `sh_expand_prologue()` and `sh_expand_epilogue()` save and restore `target_flags` because live-register calculation can temporarily toggle FPU mode flags.
  - `CUMULATIVE_ARGS` tracks integer and FP argument counts, Renesas ABI mode, forced-memory behavior, outgoing state, and skipped single-FP registers.

## Dependencies

- GCC core infrastructure:
  - RTL and tree APIs from `rtl.h`, `tree.h`, `emit-rtl.h`, `recog.h`, `expr.h`, `calls.h`, `varasm.h`, `cfgrtl.h`, `df.h`, `reload.h`, `regs.h`, and related headers.
  - Target hooks and initializers from `target.h`, `target-def.h`, and `backend.h`.
  - Gimplification and type construction APIs for varargs.
  - Scheduler hooks and instruction attributes from `sched-int.h` and `insn-attr.h`.
- SH backend headers and generated pattern APIs:
  - Uses target macros and predicates from `tm_p.h`, `tm-constrs.h`, `sh.h`-style target definitions, and generated `gen_*` functions from SH machine descriptions.
  - Depends heavily on target flags and feature macros such as `TARGET_SH2`, `TARGET_SH2A`, `TARGET_SH3`, `TARGET_SH4`, `TARGET_SH4A`, `TARGET_FPU_ANY`, `TARGET_FMOVD`, `TARGET_FDPIC`, `TARGET_RELAX`, `TARGET_HITACHI`, `TARGET_USERMODE`, `TARGET_DYNSHIFT`, and ABI macros like `NPARM_REGS`, `BASE_ARG_REG`, and `BASE_RETURN_VALUE_REG`.
- Cross-file functions referenced but not defined in this chunk:
  - `make_pass_sh_treg_combine()` and `make_pass_sh_optimize_sett_clrt()` are declared here and implemented elsewhere.
  - Numerous functions are prototyped here but implemented after line 8495, including scheduler hooks, builtin initialization/expansion, reload/address hooks, TLS helpers, mode-switch hooks, hard-register hooks, Renesas and interrupt attribute query helpers, and function-vector predicate logic.
  - Generated recognizers, predicates, constraints, and insn emitters are external to this file.

## Risks and Edge Cases

- `sh_option_override()` mutates global option flags and may silently override user choices in constrained cases. Scheduling, unwind, FDPIC, FPU math, and user-mode behavior all depend on subtle combinations of flags.
- `parse_validate_atomic_model_option()` returns the default `none` model after emitting an error. Callers must rely on GCC diagnostic flow to prevent bad codegen after invalid options.
- `prepare_move_operands()` has several reload/LRA-specific workarounds involving R0, PIC/TLS, and memory addressing. Small changes can cause reload failures or longer R0 live ranges.
- `sh_print_operand()` depends on exact operand shapes. Several cases assert or call `output_operand_lossage`; invalid MD patterns can become assembly-time or compiler-time failures.
- Constant-pool placement is highly range-sensitive. `find_barrier()` estimates instruction lengths, alignment padding, jump table size, and mova reachability. Incorrect estimates can create out-of-range PC-relative loads or misplaced tables.
- `fixup_mova()` rewrites switch-related `mova`/`casesi_worker` sequences and has different PIC/non-PIC behavior. The logic assumes specific nearby RTL patterns and may assert if reordering changes them unexpectedly.
- `split_branches()` relies on instruction addresses from `shorten_branches()` and may emit blocking instructions or far-branch trampolines. Incorrect label use counts or address assumptions can delete needed labels or leave branches out of range.
- Prologue/epilogue generation mutates `target_flags` to choose FPU precision for saves. The code saves/restores flags, but bugs here can affect surrounding emitted RTL or mode assumptions.
- Interrupt handling has special save/restore behavior for banked registers, `resbank`, FPSCR, PR, and stack switching. Incorrect attribute insertion or liveness decisions can corrupt interrupt state.
- `output_stack_adjust()` uses scavenged temporary registers and has fallback assumptions for rare epilogue cases requiring r4/r5. Fixed/global register choices can trigger assertions.
- Varargs handling contains ABI-specific paths and special little-endian SH4 complex-float behavior behind `FUNCTION_ARG_SCmode_WART`. Register save area alignment and stack fallback are subtle.
- `sh_callee_copies()` contains an explicit FIXME-style concern about returning true only for outgoing calls, indicating a known semantic uncertainty.
- The chunk ends mid-validator for `function_vector`, so the full range and side-effect behavior for that attribute is incomplete here.

## Unresolved Cross-Chunk References

- Attribute support continues after line 8495:
  - Completion of `sh2a_handle_function_vector_handler_attribute`.
  - `sh_handle_sp_switch_attribute`, `sh_handle_trap_exit_attribute`, `sh_handle_renesas_attribute`, `sh_attr_renesas_p`, `sh_cfun_attr_renesas_p`, `sh_cfun_interrupt_handler_p`, `sh_cfun_resbank_handler_p`, `sh_cfun_trap_exit_p`, and `sh_check_pch_target_flags`.
- Scheduler hook implementations are only prototyped and wired in this chunk. Bodies for `sh_adjust_cost`, `sh_issue_rate`, register-pressure accounting, queue reordering, and DFA cycle skipping appear later.
- Builtin support is only hooked in this chunk. `sh_init_builtins`, `sh_builtin_decl`, `sh_expand_builtin`, vector-mode support, FPU environment expansion, and trampoline support continue later.
- Reload and addressing hooks are mostly outside this chunk: `sh_legitimate_address_p`, `sh_legitimize_address`, `sh_delegitimize_address`, `sh_secondary_reload`, `sh_preferred_reload_class`, `sh_legitimize_address_displacement`, `sh_conditional_register_usage`, and register mode predicates are later.
- Mode-switch hook bodies (`sh_emit_mode_set`, `sh_mode_needed`, `sh_mode_after`, `sh_mode_entry`, `sh_mode_exit`, `sh_mode_priority`) are later and affect FPSCR/SZ handling referenced by prologue/epilogue and FP emitters.
- FDPIC and TLS helpers referenced in move expansion and assembly output, such as `sh_get_fdpic_reg_initial_val()` and function descriptor loading, continue after this chunk.
- `gt-sh.h` GC metadata inclusion and GTY-rooted variables appear at file end, outside this chunk.


### chunk_e158dc570be1_0002 lines 8496-12692

# Chunk Research: chunk_e158dc570be1_0002

Source path: `sources/gcc/gcc/config/sh/sh.cc`  
Line range: 8496-12692

## Scope And Role

This chunk covers a broad late-middle section of the SuperH backend implementation. It starts in the tail of the `function_vector` attribute handler, then defines attribute query helpers, target predicates, PIC/address legitimization, reload address handling, scheduler pressure heuristics, trampolines, SH builtins, floating-point environment expansion, hard-register mode hooks, C++ thunk emission, function-symbol helpers, reload/secondary-reload decisions, register-usage setup, constant legality, simple-return checks, GBR address optimization, manual combine/peephole helpers, T-bit expression recognition and splitting, FPSCR mode switching, by-pieces thresholds, and FDPIC function-descriptor helpers.

Most functions here are target hooks registered near the top of `sh.cc`, machine-description helpers called from `sh.md`/`predicates.md`/`sync.md`, or backend utilities exported through `sh-protos.h`. The chunk is not standalone: it relies on earlier option, ABI, prologue/epilogue, address-cost, branch-reorg, and compare-expansion code in the same file.

## APIs And Visible Entry Points

Externally visible or machine-description-facing functions in this chunk include:

- Attribute and ABI helpers: `sh2a_is_function_vector_call`, `sh2a_get_function_vector_number`, `sh_attr_renesas_p`, `sh_cfun_attr_renesas_p`, `sh_cfun_interrupt_handler_p`, `sh2a_function_vector_p`, `sh_cfun_resbank_handler_p`, and `sh_cfun_trap_exit_p`.
- Predicate/address helpers: `system_reg_operand`, `fp_zero_operand`, `fp_one_operand`, `tls_symbolic_operand`, `reg_unused_after`, `get_t_reg_rtx`, `fpscr_set_from_mem`, `sh_insn_length_adjustment`, `sh_legitimate_index_p`, `nonpic_symbol_mentioned_p`, `legitimize_pic_address`, `sh_legitimize_reload_address`, `sh_hard_regno_rename_ok`, `sh_vector_mode_supported_p`, `sh_frame_pointer_required`, `sh_dwarf_calling_convention`, `sh_hard_regno_caller_save_mode`, `sh_small_register_classes_for_mode_p`, `sh_mark_label`, `sh_get_pr_initial_val`, and `sh_can_use_simple_return_p`.
- Call/trampoline/function helpers: `sh_trampoline_init`, `sh_trampoline_adjust_address`, `sh_function_ok_for_sibcall`, `sh_expand_sym_label2reg`, `sh_output_mi_thunk`, `function_symbol`, `sh_load_function_descriptor`, and `sh_get_fdpic_reg_initial_val`.
- Builtin and fenv hooks: `sh_init_builtins`, `sh_builtin_decl`, `sh_expand_builtin`, `sh_atomic_assign_expand_fenv`, plus static builtin descriptors for `__builtin_sh_get_fpscr` and `__builtin_sh_set_fpscr`.
- Register and reload hooks: `sh_register_move_cost`, `sh_hard_regno_nregs`, `sh_hard_regno_mode_ok`, `sh_modes_tieable_p`, `sh_can_change_mode_class`, `sh_c_mode_for_floating_type`, `sh_preferred_reload_class`, `sh_secondary_reload`, `sh_cannot_substitute_mem_equiv_p`, `sh_legitimize_address_displacement`, `sh_movsf_ie_ra_split_p`, `sh_conditional_register_usage`, `sh_legitimate_constant_p`, `sh_lra_p`, `sh_use_by_pieces_infrastructure_p`, and `sh_cannot_force_const_mem_p`.
- Scheduler hooks and helpers: `sh_adjust_cost`, `flow_dependent_p`, `sh_pr_n_sets`, `sh_allocate_initial_value`, `sh_issue_rate`, `sh_md_init_global`, `sh_md_finish_global`, `sh_variable_issue`, `sh_md_init`, `sh_reorder`, `sh_reorder2`, and `sh_dfa_new_cycle`.
- Machine-description helpers: `sh_expand_t_scc`, `check_use_sfunc_addr`, `sh_fsca_sf2int`, `sh_fsca_int2sf`, `sh_init_cumulative_args`, `sh_gen_truncate`, `sh_contains_memref_p`, `sh_loads_bankedreg_p`, `sh_find_equiv_gbr_addr`, `sh_insn_operands_modified_between_p`, `sh_is_nott_insn`, `sh_movt_set_dest`, `sh_movrt_set_dest`, `sh_reg_dead_or_unused_after_insn`, `sh_remove_reg_dead_or_unused_notes`, `sh_check_add_incdec_notes`, `sh_remove_overlapping_post_inc`, `sh_peephole_emit_move_insn`, `sh_try_omit_signzero_extend`, `sh_split_movrt_negc_to_movt_xor`, `sh_find_extending_set_of_reg`, `sh_split_tst_subregs`, `sh_recog_treg_set_expr`, `sh_recog_treg_set_expr_not_01`, `sh_in_recog_treg_set_expr`, and `sh_split_treg_set_expr`.

Important static helpers/classes include `branch_dest`, `emit_fpu_switch`, `get_free_reg`, `sequence_insn_p`, `sh_find_mov_disp_adjust`, `sh_legitimize_address`, `sh_delegitimize_address`, `mark_constant_pool_use`, `sh_can_follow_jump`, `find_set_regmode_weight`, `find_insn_regmode_weight`, `find_regmode_weight`, `rank_for_reorder`, `swap_reorder`, `ready_reorder`, `find_r0_life_regions`, `high_pressure`, `sh_emit_storesi`, `sh_emit_storehi`, `emit_load_ptr`, `scavenge_reg`, `extract_sfunc_addr`, `base_reg_disp`, `sh_find_base_reg_disp`, `sh_unspec_insn_p`, `scope_counter`, `sh_try_split_insn_simple`, and `sh_emit_mode_set` with its mode-switching query hooks.

## Control Flow

The attribute section validates `sp_switch`, `trap_exit`, and `renesas` attributes and exposes boolean queries used by ABI, interrupt, resbank, trap-exit, DWARF, and mode-exit decisions. `sh2a_is_function_vector_call` and `sh2a_get_function_vector_number` use `SYMBOL_FLAG_FUNCVEC_FUNCTION` plus declaration attributes to identify and number SH2A function-vector calls.

Predicate and address handling starts with small RTL predicates for system registers, FP constants, and TLS symbols. `reg_unused_after` scans forward from an instruction, with special handling for `SEQUENCE`, calls, jumps, and delay slots, to decide whether a reload register can be reused. `get_t_reg_rtx` lazily creates a GC-managed T-register RTL. FPSCR memory switching creates a synthetic external `__fpscr_values` array and emits either direct indexed memory or scratch-register address code depending on pseudo availability.

Instruction-length adjustment accounts for unfilled delay slots, forced SH2 conditional-branch delay slots, and SH-DSP assembler statements whose textual forms expand beyond the default length. The inline-asm parser scans logical lines, handles labels, and adds extra bytes for parallel-processing and `repeat` pseudo-insns.

Address legitimacy allows base registers, pre-decrement/post-increment, GBR, GBR displacement, base-plus-displacement, and base-plus-R0 forms subject to mode size, SH2A displacement, and FP double-move constraints. PIC legitimization rewrites symbol/label addresses through GOT, GOTOFF, PLT, FDPIC function-descriptor, or TLS-preserving paths. Reload address legitimization rebases oversized displacements with a two-level `PLUS`, pushes reloads for base-register materialization, and disables itself under LRA.

Scheduler control flow adjusts dependence costs for SH4/ST40 details such as auto-increment loads, calls, special-function calls, dynamic shift operands, LS-group-to-DFP latency, and double-precision low-word readiness. The sched1 pressure hooks precompute per-insn SImode/SFmode birth/death weights and R0 live-region counts, then reorder ready queues by original order and skip bounded cycles when pressure is high.

Trampoline initialization writes target instruction words and data slots into the trampoline memory. FDPIC trampolines include an initial function descriptor and GOT load sequence; non-FDPIC trampolines use the shorter classic static-chain/function-address sequence. SH4 targets invalidate the instruction cache either through `__ic_invalidate` or inline `ic_invalidate_line`.

Builtin initialization walks `bdesc`, builds or reuses function types from compact signature descriptors, registers enabled builtins, and records the FPSCR get/set declarations. Builtin expansion maps call arguments to MD operands, coerces modes, copies invalid operands to registers, selects the generated insn by operand count, emits it, and returns the target if any. Atomic fenv expansion builds tree expressions around those FPSCR builtins and `__atomic_feraiseexcept`.

Register-mode hooks encode SH-specific constraints: special registers mostly accept `SImode`, FPUL accepts `SI/SF`, FP registers have alignment and mode restrictions, XD registers accept `DFmode`, and vector modes have narrow placement rules. Secondary reload chooses intermediary classes or reload patterns for GBR memory, FP immediates, FPUL/system-register transfers, FP/general transfers, QI/HI displacement memory using R0, and stack subregs. Conditional register usage fixes invalid registers, reserves PIC/FDPIC registers, adjusts Renesas MAC call-saved behavior, fills `SIBCALL_REGS`, and marks FPSCR pseudo-mode registers call-saved.

The thunk emitter synthesizes a complete thunk function: it finds the `this` argument under the active ABI, adjusts it by `delta` and optional vcall offset, chooses scratch registers, emits a sibling call to the target using PIC/FDPIC or direct-call forms, runs a small compilation tail (`split_all_insns_noflow`, `sh_reorg`, `shorten_branches`, final output), and restores global completion flags.

The address optimization section traces memory addresses backward through dataflow definitions to recover a base register plus displacement. `sh_find_equiv_gbr_addr` uses this to turn ordinary memory references into equivalent `GBR+disp` references only when the expression is side-effect-free, dataflow is available, GBR definitions are safe, and the final displacement is legal.

Manual combine and peephole helpers identify nott/movt/movrt patterns, maintain REG_INC notes after peephole2, avoid overlapping post-increment move hazards, inspect logical expressions derived from T-bit stores, omit redundant sign/zero extensions from T-derived values, and replace selected `movrt_negc` forms with `movt` plus xor when a later duplicate T-setting comparison can be deleted.

The extending-set logic finds whether a register was explicitly zero/sign extended or implicitly sign extended by a QI/HI memory load. It can reuse the extended destination, insert a copy if the destination is modified before use, or replace a non-extending QI/HI load with an extending load while preserving the original lowpart value. `sh_split_tst_subregs` uses that information to avoid unnecessary masks when splitting subreg T tests.

T-bit expression recognition uses a scoped recursion counter, temporary dummy insns, reentrant `recog`, and comparison reversal to decide whether an expression can set T. Splitting builds a raw `(set T x)` insn, recognizes or reverses it, recursively applies MD splitters through `sh_try_split_insn_simple`, emits the resulting chain, and tracks or removes a trailing `nott` according to the outer pattern's needs.

Mode switching emits either SH4A/SH4-300 PR/SZ toggles or general FPSCR read-modify-write sequences. `sh_mode_needed`, `sh_mode_after`, `sh_mode_entry`, `sh_mode_exit`, and `sh_mode_priority` feed GCC's mode-switching pass with instruction attributes, Renesas exit behavior, and single/double priority.

## State And Data

Persistent or mutable state in this chunk includes:

- GC roots `t_reg_rtx`, `fpscr_values`, `sh_fsca_sf2int_rtx`, and `sh_fsca_int2sf_rtx`.
- Scheduler globals `regmode_weight`, `curr_regmode_pressure`, `r0_life_regions`, `skip_cycles`, and `cached_can_issue_more`.
- Target/ABI globals and flags read or temporarily modified: `target_flags`, `sh_lra_flag`, `sh_div_strategy`, `reload_completed`, `epilogue_completed`, `crtl->uses_only_leaf_regs`, `current_function_decl`, `flag_pic`, `flag_expensive_optimizations`, `flag_reorder_blocks_and_partition`, `optimize`, and `optimize_size`.
- Register property arrays and sets: `fixed_regs`, `call_used_regs`, `reg_class_contents[SIBCALL_REGS]`, `regs_invalidated_by_call`, `df_get_live_in`, `DF_REG_DEF_CHAIN`, and `DF_REG_DEF_COUNT`.
- Builtin tables and declarations: `signature_args`, `bdesc`, `sh_builtin_get_fpscr`, and `sh_builtin_set_fpscr`.
- RTL and tree nodes are mutated in many places: `SYMBOL_REF_FLAGS`, `LABEL_NUSES`, `LABEL_REFS` deletion flags, `PATTERN`, `PREV/NEXT_INSN`, `REG_NOTES`, `INSN_CODE`, `INSN_LOCATION`, `CALL_INSN_FUNCTION_USAGE`, `SIBLING_CALL_P`, and generated tree expressions for fenv hooks.
- Reentrant recognition state is saved/restored through `recog_data`, while `sh_recog_treg_set_expr_reent_count` prevents nested T-expression recognition beyond supported depth.

## Dependencies

This chunk depends on GCC RTL, reload/LRA, scheduler, dataflow, target-hook, tree, builtin, and final-output infrastructure: `rtx`, `rtx_insn`, `tree`, `machine_mode`, `HARD_REG_SET`, `recog`, `split_insns`, `emit_insn`, `push_reload`, `df_ref`, `note_stores`, `shorten_branches`, `final`, `add_builtin_function`, `build_call_expr`, mode-switching hooks, and many generated `gen_*` insn functions.

It depends heavily on SH target headers and machine descriptions for register numbers/classes, predicates, attributes, constraints, unspec codes, and generated insn codes. Examples include `T_REG`, `PR_REG`, `GBR_REG`, `PIC_REG`, `R0_REG`, `R1_REG`, `FPUL_REG`, `FPSCR_REG`, `MACH_REG`, `MACL_REG`, `TARGET_SH*`, `TARGET_FDPIC`, `TARGET_FMOVD`, `TARGET_HITACHI`, `TARGET_FPU_*`, `UNSPEC_*`, `UNSPECV_*`, `TYPE_*` attributes, `FP_MODE_*`, `FPSCR_PR`, `FPSCR_SZ`, `MAYBE_BASE_REGISTER_RTX_P`, `MAYBE_INDEX_REGISTER_RTX_P`, `GOTOFF_P`, `gbr_displacement`, and generated functions such as `gen_symGOT2reg`, `gen_symGOTOFF2reg`, `gen_sym_label2reg`, `gen_sibcall*`, `gen_extendqisi2`, `gen_zero_extendhisi2`, `gen_nott`, and `gen_lds_fpscr`.

Cross-file declarations are in `sources/gcc/gcc/config/sh/sh-protos.h`; many consumers are in `sh.md`, `predicates.md`, `sync.md`, and `sh_treg_combine.cc`. Hook registration for the functions in this chunk is visible earlier in `sh.cc` through `TARGET_*` macros.

## Risks And Edge Cases

- The requested range begins inside the final block of `sh2a_handle_function_vector_handler_attribute`, so the full validation of `function_vector` arguments is outside this chunk.
- `reg_unused_after` intentionally ignores labels and is conservative around jumps, annulled branches, calls, and sequence delay slots. Incorrect liveness assumptions here can produce invalid reload reuse.
- `sh_insn_length_adjustment` parses inline asm text heuristically. Labels, quoted strings, logical separators, `pref`, `prnd`, and `repeat` must remain distinguished to avoid wrong branch shortening.
- PIC/FDPIC address handling has ABI-sensitive cases for weak functions, read-only/external/sectioned data, writable data, TLS, function descriptors, PLT, and GOTOFF restrictions. Misclassification can generate relocations the ABI cannot support.
- Reload displacement rebasing has legacy constraints: QI/HI displacement moves are deliberately not legitimized because of R0 constraints, SH2E SFmode and SH4 DFmode have special exclusions, and LRA bypasses the old reload path.
- Scheduler pressure heuristics rely on REG_DEAD/REG_UNUSED notes, old UIDs, R0 live-region counting, and fixed thresholds. Bad notes or unexpected UIDs can distort scheduling or register pressure.
- `sh_output_mi_thunk` temporarily sets `reload_completed` and `epilogue_completed`, emits and finalizes code manually, and assumes scratch registers are available. Errors here can leak global state or produce invalid thunks under unusual fixed/call-saved register options.
- Builtin signature descriptors encode result and argument types compactly; `sh_expand_builtin` assumes the descriptor, insn operand modes, predicates, and generator arity agree.
- `sh_hard_regno_mode_ok`, `sh_modes_tieable_p`, and `sh_can_change_mode_class` must match reload/LRA behavior for FP/XD/vector/subreg cases. Mismatches can cause allocation failures or invalid subregs.
- Secondary reload decisions are dense and architecture-specific, especially for FPUL, FPSCR, FP/general transfers, stack subregs, QI/HI displacement operands, and the LRA-specific `NO_REGS` case.
- GBR optimization traces definitions through dataflow and bails out for calls or non-call definitions depending on call-clobber status. The comments note unresolved precision around use-after-def across calls or `store_gbr`.
- Peephole helpers that insert, delete, or move insns must preserve REG_INC and dead/unused notes. `sh_split_movrt_negc_to_movt_xor` deletes a later T-setting insn only after checking operand modification, volatility, side effects, traps, and T-bit use.
- T-bit recognition and splitting perform reentrant `recog`/`split_insns` and temporarily mutate comparison codes and modes. The recursion guard and `recog_data` restoration are critical for deterministic codegen and debug-compare stability.
- `sh_find_extending_set_of_reg` only searches within adjacent instruction flow using the supplied step function and has FIXME notes for predecessor basic blocks and chained extensions.
- Mode switching has separate fast toggle and read-modify-write paths. The Renesas ABI can request `FP_MODE_NONE` at exit, so callers must tolerate no forced normal FPSCR mode on return.
- FDPIC descriptor loading must preserve load order; `sh_load_function_descriptor` inserts a blockage between function-address and GOT loads to satisfy ABI requirements.

## Unresolved Cross-Chunk References

- The beginning of `sh2a_handle_function_vector_handler_attribute` and preceding attribute insertion logic are before line 8496.
- Earlier target hook registration and macro definitions explain why many static functions in this chunk are live, but the full declarations are outside this range.
- Branch reorganization, constant-pool window management, `add_constant`, `dump_table`, `find_barrier`, `gen_block_redirect`, and several helpers used by `mark_constant_pool_use` and `branch_dest` are defined in earlier chunks.
- Prologue/epilogue helpers used by `sh_can_use_simple_return_p`, such as `calc_live_regs` and `rounded_frame_size`, are outside this chunk.
- ABI argument and return helpers called by thunk/cumulative-args code, including `sh_struct_value_rtx`, `sh_function_arg`, `sh_function_arg_advance`, and return-in-memory logic, are mostly defined before this range.
- Cost helpers, constraints, predicates, register-class macros, and generated insn attributes come from SH headers and MD files rather than this chunk.
- `set_of_reg`, `sh_extending_set_of_reg`, and `sh_treg_insns` declarations are in `sh-protos.h`; this chunk provides some method implementations and consumers.
- MD consumers of T-bit splitting, GBR optimization, movsf RA splitting, function-descriptor loading, and peephole move helpers are in `sh.md`, `predicates.md`, and `sync.md`.
- The generated GC metadata included by `#include "gt-sh.h"` is not visible in this chunk.

