# Chunk Research: chunk_935161db5ee6_0001

Source: `sources/gcc/gcc/config/i386/i386.cc`
Line range: 1-9015

## Scope Summary

This chunk opens the GCC i386/x86-64 backend implementation. It establishes target-wide register maps, ABI and calling-convention helpers, argument and return classification, varargs handling, special constant emission, thunk/PIC support, frame-layout computation, prologue save helpers, stack probing, and the start of stack-realignment finalization.

The chunk is not self-contained: many target hooks and helpers declared or used here are implemented later in `i386.cc` or in adjacent i386 backend files. The last function in this chunk, `ix86_finalize_stack_frame_flags`, is cut off at line 9015 and continues in the next chunk.

## Major APIs And Entry Points

- Target initialization/state globals:
  - `ix86_tune_cost`, `ix86_cost`, `ix86_schedule`, `ix86_tune`, `ix86_arch`.
  - Stack-boundary globals: `ix86_preferred_stack_boundary`, `ix86_user_incoming_stack_boundary`, `ix86_default_incoming_stack_boundary`, `ix86_incoming_stack_boundary`.
  - ABI and varargs globals: `sysv_va_list_type_node`, `ms_va_list_type_node`, `x86_mfence`, `internal_label_prefix`.
  - Register-class and debugger/DWARF maps: `regclass_map`, `debugger_register_map`, `debugger64_register_map`, `svr4_debugger_register_map`.

- Register and ABI policy:
  - `ix86_conditional_register_usage` filters accessible/call-used registers based on target mode, MMX/SSE/AVX512/APX availability, ABI, and `no_caller_saved_registers`.
  - `ix86_function_arg_regno_p`, `ix86_function_type_abi`, `ix86_function_abi`, `ix86_cfun_abi`, `ix86_call_abi_override`.
  - `ix86_get_callcvt`, `ix86_comp_type_attributes`, `ix86_function_regparm`, `ix86_function_sseregparm`.
  - `ix86_type_no_callee_saved_registers_p`, `ix86_function_ms_hook_prologue`, `ix86_function_naked`.

- Inlining, sibcalls, and return ABI:
  - `ix86_can_inline_p` checks target-option compatibility between caller and callee.
  - `ix86_function_ok_for_sibcall` validates tail/sibling-call ABI safety.
  - `ix86_return_pops_args`, `ix86_keep_aggregate_return_pointer`.
  - `ix86_function_value`, `ix86_function_value_1`, `function_value_32`, `function_value_64`, `function_value_ms_32`, `function_value_ms_64`, `ix86_libcall_value`.
  - `ix86_return_in_memory`, `ix86_function_value_regno_p`, `ix86_promote_function_mode`.

- Argument classification and passing:
  - `init_cumulative_args` initializes `CUMULATIVE_ARGS`.
  - `type_natural_mode` selects vector ABI modes independent of middle-end mode fallback.
  - `classify_argument`, `merge_classes`, `examine_argument`, `construct_container` implement SysV x86-64 ABI eightbyte classification.
  - `function_arg_32`, `function_arg_64`, `function_arg_ms_64`, `ix86_function_arg`.
  - `function_arg_advance_32`, `function_arg_advance_64`, `function_arg_advance_ms_64`, `ix86_function_arg_advance`.
  - `ix86_pass_by_reference`, `ix86_function_arg_boundary`, and compatibility helpers for alignment warnings.

- Varargs:
  - `ix86_build_builtin_va_list`, `ix86_build_builtin_va_list_64`, `ix86_canonical_va_list_type` forward declaration, `is_va_list_char_pointer`.
  - `setup_incoming_varargs_64`, `setup_incoming_varargs_ms_64`, `ix86_setup_incoming_varargs`.
  - `ix86_va_start`, `ix86_gimplify_va_arg`.

- Assembly and code emission helpers:
  - `ix86_asm_output_function_label`, `ix86_asm_output_labelref`.
  - `x86_64_elf_select_section`, `x86_64_elf_section_type_flags`, `x86_64_elf_unique_section`, `x86_elf_aligned_decl_common`, `x86_output_aligned_bss`.
  - `output_set_got`, `gen_push`, `gen_pushfl`, `gen_pop`, `gen_popfl`, `gen_push2`.
  - `standard_80387_constant_p`, `standard_80387_constant_opcode`, `standard_80387_constant_rtx`.
  - `standard_sse_constant_p`, `standard_sse_constant_opcode`, `ix86_output_ssemov`.

- Frame, prologue, epilogue, and stack probing:
  - `ix86_using_red_zone`, `ix86_target_stack_probe`, `ix86_can_use_return_insn_p`.
  - `ix86_frame_pointer_required`, `ix86_setup_frame_addresses`, `ix86_compute_frame_layout`.
  - `ix86_save_reg`, `ix86_nsaved_regs`, `ix86_nsaved_sseregs`, `ix86_can_eliminate`, `ix86_initial_elimination_offset`.
  - `ix86_emit_save_regs`, `ix86_emit_save_reg_using_mov`, `ix86_emit_save_regs_using_mov`, `ix86_emit_save_sse_regs_using_mov`.
  - `pro_epilogue_adjust_stack`, `find_drap_reg`, `ix86_get_drap_rtx`, `ix86_internal_arg_pointer`.
  - `ix86_adjust_stack_and_probe`, `output_adjust_stack_and_probe`, `ix86_emit_probe_stack_range`, `output_probe_stack_range`.
  - `ix86_find_max_used_stack_alignment` and supporting DF/dominance helpers.

- Indirect branch and PIC thunks:
  - `indirect_thunk_need_prefix`, `indirect_thunk_name`, `output_indirect_thunk`, `output_indirect_thunk_function`, `get_pc_thunk_name`, `ix86_code_end`.
  - These emit retpoline-style thunks, return thunks, and i386 PIC base thunks at file end.

## Control Flow Notes

- Register usage setup starts from static register maps and target feature bits, then clears inaccessible hard registers for unsupported architectural features. `CLOBBERED_REGS` is recomputed from call-used general registers.

- ABI choice is layered:
  - Global default ABI comes from `ix86_abi`.
  - Function/type attributes `ms_abi`, `sysv_abi`, `cdecl`, `stdcall`, `fastcall`, `thiscall`, `regparm`, `sseregparm`, `preserve_none`, `no_callee_saved_registers`, and related attributes refine behavior.
  - `init_cumulative_args` snapshots ABI/calling-state into `CUMULATIVE_ARGS`, then argument location and advancement functions consume and mutate that state.

- SysV x86-64 aggregate passing follows a recursive classification flow:
  - `classify_argument` maps fields/elements/modes into up to `MAX_CLASSES` eightbyte classes.
  - `merge_classes` applies ABI class merge rules.
  - `examine_argument` counts needed integer/SSE registers or rejects memory-passed cases.
  - `construct_container` builds a register or `PARALLEL` return value understood by the GCC call-expansion interface.

- i386 and MS x64 argument passing take separate paths:
  - i386 uses `regparm`, fastcall/thiscall, optional SSE/MMX argument registers, and stack fallback.
  - MS x64 uses four integer parameter slots, shadow-space semantics, by-reference aggregate passing for unsupported sizes, and duplicate GPR/SSE location for unnamed floating varargs.

- Varargs setup is split by ABI:
  - SysV x86-64 builds a `__va_list_tag` array with `gp_offset`, `fp_offset`, `overflow_arg_area`, and `reg_save_area`, saves remaining incoming GPR/SSE argument registers, and gimplifies `va_arg` by checking offsets against register-save-area bounds before falling back to overflow stack area.
  - MS x64 and i386 use char-pointer style lists, with MS x64 saving remaining register arguments into the home area.
  - Split-stack varargs can redirect `va_start` through `cfun->machine->split_stack_varargs_pointer`.

- Frame layout is computed after save-register decisions and stack-alignment requirements are known:
  - `ix86_compute_frame_layout` chooses fast vs push/pop prologues, counts saved GPR/SSE registers, reserves varargs and outgoing-argument areas, handles DRAP/realigned stack frames, red-zone use, SEH restrictions, APX `push2/pop2`, and MS-to-SysV xlogue stubs.
  - Prologue save emission uses either `push`, APX paired push, or `mov` to frame slots. CFA notes are attached or queued to keep unwind state consistent.
  - Stack probing either emits inline probes for small bounded ranges or generates loops using scratch registers.

## State Mutations

- `cfun->machine` is central. This chunk reads/writes:
  - ABI and calling flags: `call_abi`, `call_saved_registers`, `silent_p`, `arg_reg_available`, `outgoing_args_on_stack`, `func_type`, `preserve_none_abi`.
  - Frame state/layout: `frame`, `fs`, `stack_frame_required`, `accesses_prev_frame`, `split_stack_varargs_pointer`, `no_drap_save_restore`.
  - Prologue/epilogue decisions: `use_fast_prologue_epilogue`, `call_ms2sysv`, `call_ms2sysv_extra_regs`, `call_ms2sysv_pad_in`, `reg_is_wrapped_separately`.
  - Flags for red-zone, labels, indirect branches, PIC/TLS calls, and stack alignment.

- `crtl` is updated for stack behavior:
  - `preferred_stack_boundary`, `stack_alignment_needed`, `stack_alignment_estimated`, `need_drap`, `drap_reg`, `return_rtx`, `args`, `outgoing_args_size`, profiling/leaf/tail-call state.
  - CFA-related tracking is mirrored in `cfun->machine->fs`.

- File/static state includes:
  - 80387 constant table initialization (`ext_80387_constants_table`, `ext_80387_constants_init`).
  - Indirect thunk emission flags (`indirect_thunk_needed`, `indirect_thunks_used`, `indirect_return_needed`, `indirect_return_via_cx`, `indirectlabelno`).
  - PIC thunk tracking (`pic_labels_used`).
  - Queued unwind restore notes (`queued_cfa_restores`).
  - Static warning guards for ABI diagnostics and one-time errors.

## Dependencies

- GCC middle-end and RTL infrastructure:
  - Tree/type APIs: `TREE_CODE`, `TYPE_MODE`, `TYPE_FIELDS`, `TYPE_ATTRIBUTES`, `TYPE_ALIGN`, `AGGREGATE_TYPE_P`, `VECTOR_TYPE_P`, `build_decl`, `layout_type`, gimplification helpers.
  - RTL APIs: `rtx`, `rtx_insn`, `gen_rtx_*`, `emit_insn`, `emit_move_insn`, `REG_P`, `MEM_P`, `SUBREG_P`, `PATTERN`, `single_set`, `note_stores`.
  - Dataflow/dominance: `df_get_live_out`, `DF_REG_USE_CHAIN`, `DF_REG_DEF_CHAIN`, `calculate_dominance_info`, `dominated_by_p`.
  - Cgraph/IPA summaries for inlining and local calling convention optimizations.

- i386 target headers and generated machine descriptions:
  - Register numbers/classes/macros from i386 target headers, e.g. `AX_REG`, `FIRST_SSE_REG`, `GENERAL_REGNO_P`, `SSE_REGNO_P`, `TARGET_*`, `VALID_*_MODE`.
  - Generated RTL patterns such as `gen_set_got`, `gen_set_got_rex64`, `gen_pushp_di`, `gen_push2_di`, `gen_adjust_stack_and_probe`, `gen_probe_stack_range`, `gen_pro_epilogue_adjust_stack_add`.

- Object/debug/unwind output:
  - ELF section categorization and named-section APIs.
  - DWARF CFI output through `dwarf2out_*`, `REG_CFA_*` notes, and `ASM_*` hooks.
  - Mach-O, PE/COFF, VxWorks, SEH, split-stack, CET, retpoline, and stack-clash configuration macros.

## Risks And Fragile Areas

- ABI classification has many historical compatibility branches. Changes to `classify_argument`, vector natural modes, zero-width bit-field handling, or alignment warnings can silently change binary interfaces.

- `construct_container` and related return-value functions must match both call expansion and `ix86_return_in_memory`; disagreement can produce wrong-code ABI mismatches.

- Varargs handling is sensitive to register-save-area size, alignment, and ABI-specific `va_list` identity. The code intentionally tags SysV/MS va_list variants because LTO type merging can produce distinct main variants.

- Several one-time diagnostics are guarded by static booleans. This avoids repeated warnings but can hide multiple distinct locations after the first warning.

- Frame layout depends on stable answers across repeated calls. The comment in `ix86_compute_frame_layout` notes that register allocation may fail if prologue shape changes nondeterministically.

- Stack probing and stack-clash protection rely on exact probe intervals, CFA updates, scratch-register liveness, and implicit probes from pushes/frame-pointer saves. Off-by-one or residual-size mistakes are security-sensitive.

- Red-zone use is disabled for several cases, including local indirect jumps with thunks, special save-all attributes, asm red-zone clobbers, PIC thunks, and TLS descriptor calls. Any missed condition risks stack corruption below `%rsp`.

- APX EGPR and `push2/pop2` paths add newer register and paired-save behavior alongside legacy assumptions about alignment and register encoding. These paths should be reviewed carefully with unwind info and stack alignment.

- Indirect thunk output directly emits assembler while temporarily creating synthetic functions. It mutates `current_function_decl`/`cfun` and must restore compiler state exactly.

- `ix86_find_max_used_stack_alignment` uses dataflow and dominance to infer stack-slot accesses through derived registers. This is conservative but complex; incorrect classification can lead to insufficient stack realignment or unnecessary frames.

## Unresolved Cross-Chunk References

- `ix86_finalize_stack_frame_flags` begins at lines 8993-9015 and continues after this chunk. Its final effects on `stack_realign_needed`, `frame_pointer_needed`, and recomputation of frame layout are not visible here.

- Forward declarations near the top are implemented outside this line range or later in the file: `ix86_print_operand_address_as`, `ix86_emit_restore_reg_using_pop`, `ix86_static_chain`, `ix86_canonical_va_list_type`, `split_stack_prologue_scratch_regno`, and `i386_asm_output_addr_const_extra`.

- Prologue/epilogue emission is only partially visible. Restore paths, full epilogue generation, shrink-wrap handling, SEH unwind emission, and final target hook registration likely appear later.

- Many predicates and generated patterns are defined in `.md` files or other i386 sources, including operand predicates, instruction attributes, xlogue layout helpers, and APX/CET/SLS-specific pattern support.

- Several globals referenced here are defined elsewhere in the i386 backend, such as TLS descriptor state, PIC thunk state, stack realignment flags, `ix86_force_drap`, `ix86_static_chain_on_stack`, and target option masks.

