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
