# Chunk Research: chunk_85c87ad8fe89_0001

Source path: `sources/gcc/gcc/config/pa/pa.cc`  
Line range: 1-8827

## Scope

This chunk covers the first 8,827 lines of GCC's PA-RISC/HPPA target implementation. It includes target hook registration, option handling, builtin registration and expansion, PIC/TLS address lowering, address and RTL cost hooks, move emission, constant and block operation output, assembler operand printing, frame layout and prologue/epilogue expansion, profiling, return-address support, scheduling cost hooks, branch and call output, millicode calls, secondary reloads, varargs, symbol encoding, and the beginning of C++ MI thunk output.

The chunk ends in the middle of `pa_asm_output_mi_thunk`, immediately after the SOM PIC public-function thunk case emits the delta adjustment at line 8827. The remaining thunk cases, thunk cleanup, and any final `last_address`/`total_code_bytes` accounting are outside this chunk.

## APIs And Entry Points

The file installs many PA target hooks into `targetm` via `#undef/#define TARGET_*` mappings before `struct gcc_target targetm = TARGET_INITIALIZER`. Hook implementations fully or partly visible in this chunk include:

- Option and setup hooks: `pa_option_override`, `fix_range`, `pa_init_machine_status`.
- Assembly hooks: `pa_assemble_integer`, `pa_output_function_epilogue`, `pa_print_operand_punct_valid_p`, `pa_asm_output_mi_thunk` beginning, `pa_file_end` only forward-declared here, and several file-start helpers.
- Value/calling hooks declared here but mostly implemented after this chunk: `pa_function_value`, `pa_libcall_value`, `pa_function_arg`, `pa_function_arg_advance`, `pa_arg_partial_bytes`, `pa_function_arg_boundary`, `pa_struct_value_rtx`, `pa_return_in_memory`.
- Address and constant hooks: `hppa_legitimize_address`, `pa_cannot_force_const_mem`; `pa_legitimate_constant_p` and `pa_legitimate_address_p` are declared but implemented after this chunk.
- Cost/scheduler hooks: `hppa_register_move_cost`, `hppa_address_cost`, `hppa_rtx_costs`, `pa_adjust_cost`, `pa_issue_rate`, `pa_adjust_insn_length`.
- Builtin hooks: `pa_init_builtins`, `pa_expand_builtin`, `pa_builtin_decl`, `hppa_builtin_saveregs`, `hppa_va_start`, `hppa_gimplify_va_arg_expr`, `pa_scalar_mode_supported_p`.
- Reload/register hooks: `pa_secondary_reload`, `pa_secondary_memory_needed`, `pa_extra_live_on_entry`.
- ABI and frame helpers exported to generated patterns or macros: `pa_compute_frame_size`, `pa_output_function_label`, `pa_expand_prologue`, `pa_expand_epilogue`, `pa_can_use_return_insn`, `hppa_pic_save_rtx`, `hppa_profile_hook`, `pa_return_addr_rtx`, `pa_eh_return_handler_rtx`.
- Output helpers used by machine descriptions: `pa_emit_move_sequence`, `pa_singlemove_string`, `pa_output_move_double`, `pa_output_fp_move_double`, `pa_output_block_move`, `pa_output_block_clear`, `pa_output_and`, `pa_output_64bit_and`, `pa_output_ior`, `pa_output_64bit_ior`, `pa_output_ascii`, `pa_print_operand`, `pa_output_global_address`, `pa_output_mul_insn`, `pa_emit_hpdiv_const`, `pa_output_div_insn`, `pa_output_mod_insn`, `pa_output_arg_descriptor`, branch helpers, call helpers, and label encoding helpers.

The opening `pa_fpstore_bypass_p` is a scheduler bypass predicate: it recognizes FP store/load-store insns and allows bypassing when the stored mode size matches the producing insn's source mode size.

## Control Flow

Target initialization starts with `pa_option_override`. It consumes deferred `-mfixed-range=` options, marks requested registers fixed, forces soft-float if all FP registers are fixed, rejects incompatible PIC modes, disables unsupported debug/partitioning/stack-protector behavior, normalizes PIC/PIE settings, adjusts assembler integer op availability, and assigns `init_machine_status`.

Builtin flow is split between FPU builtins and HPUX long-double support. `pa_init_builtins` registers FPSR accessors when hardware FP is enabled, maps HPUX finite names, and registers `__float128`/quad helper builtins when `HPUX_LONG_DOUBLE_LIBRARY` is active. `pa_expand_builtin` either emits generated insns for FPSR access, delegates quad library builtins to `expand_call`, or materializes infinity constants from the constant pool.

Address lowering flows through `hppa_legitimize_address`. It first canonicalizes indexed address register order for space-register targets, handles TLS references through `legitimize_tls_address`, and handles PIC through `legitimize_pic_address`. PIC lowering emits DLT loads for data and function labels, forces function labels through memory/plabel paths, sets `crtl->uses_pic_offset_table`, marks pointer registers, and adds `REG_EQUAL`/label notes where needed. TLS lowering supports global-dynamic, local-dynamic, initial-exec, and local-exec models using generated PA TLS patterns and `__tls_get_addr`. Non-PIC addressing then rewrites large `REG/SYMBOL + CONST` offsets, scaled index forms, and symbolic-plus-index expressions to better PA addressing sequences.

Move emission is centered on `pa_emit_move_sequence`. It breaks out unsupported indexed or large-offset memory addresses, handles reload substitutions, emits secondary reload sequences for FP loads/stores, constant-to-FP loads, and SAR loads, preserves `REG_POINTER` information for register copies and pointer-valued MEMs, lowers symbolic/PIC/TLS constants, splits large integer constants into `HIGH`/`LO_SUM`, `PLUS`, or 64-bit insertion sequences, and otherwise lets normal move expansion proceed.

Assembler output helpers translate RTL to PA assembly templates. Single and double moves choose `ldi`, `ldil`, `ldo`, `zdepi`, memory operations, or register copies; doubleword moves handle register-pair ordering, FP/GR transfers via stack slots, auto-inc/dec memory, indexed memory, and overlap hazards. Block move/clear helpers emit aligned unrolled loops with residual handling, while companion length calculators keep branch shortening estimates in bytes.

Frame control flow is handled by `pa_compute_frame_size`, `pa_expand_prologue`, and `pa_expand_epilogue`. Frame size calculation rounds locals, adds frame-pointer/filler space, EH return data slots, callee-saved GR/FP saves, outgoing args, frame marker space, and final stack alignment. The prologue saves RP, optionally creates a hard frame pointer, handles large frame adjustments with `%r1`, saves EH data and callee-saved registers, saves PIC register `%r19` for 32-bit PIC frames, and stores FP registers with unwind notes. The epilogue restores RP early when possible, restores saved registers, restores FP registers, blocks scheduling before stack deallocation, resets SP/FP, applies EH return stack adjustment, and leaves final return emission to patterns.

Branch output is delay-slot and length sensitive. `branch_to_delay_slot_p`, `branch_needs_nop_p`, and `use_skip_p` inspect nearby active insns and labels. `pa_output_cbranch`, `pa_output_bb`, `pa_output_bvb`, `pa_output_dbra`, and `pa_output_movb` choose short branches, nullified branches, skip forms, reversed conditions, and long branch fallback through `pa_output_lbranch`. Long branch output saves `%r1` in a frame-marker slot, materializes the destination by portable, PIC, or absolute sequence, branches, and restores `%r1` in the delay slot.

Call output is similarly length driven. `pa_attr_length_millicode_call`, `pa_output_millicode_call`, `pa_attr_length_call`, `pa_output_call`, `pa_attr_length_indirect_call`, and `pa_output_indirect_call` select direct PC-relative branches, absolute long branches, PIC PC-relative sequences, plabel-based indirect calls, inline `$$dyncall` sequences, and portable runtime forms. The call code accounts for delay slots, named sections, `total_code_bytes`, local binding, SOM/GAS limitations, 32-bit argument descriptors, FP argument relocation copies, PA 1.x space-register setup, PA 2.0 `bve`, and 64-bit function descriptors.

The chunk begins `pa_asm_output_mi_thunk`: it starts a thunk function, decides whether direct IA-relative branching is safe, handles 64-bit, portable-runtime, and SOM PIC public-function cases, and adjusts `this` in `%r26` by `delta`. The function continues in the next chunk.

## State And Data

Important persistent or per-function state visible in this chunk:

- `targetm`, initialized from target hook macros.
- SOM-only section pointers: `som_readonly_data_section`, `som_one_only_readonly_data_section`, `som_one_only_data_section`, `som_tm_clone_table_section`.
- Prologue/epilogue state: `gr_saved`, `fr_saved`, `rp_saved`, `actual_fsize`, `local_fsize`, `save_fregs`.
- Code-size tracking: `total_code_bytes` and `last_address`, used for long-call/thunk reachability decisions.
- Deferred plabel storage: `deferred_plabels` and `n_deferred_plabels`, populated by `pa_get_deferred_plabel` and emitted by `output_deferred_plabels`.
- Builtin tables: `pa_builtins` and `pa_builtins_icode`.
- TLS libfunc cache: `gen_tls_tga`.
- Profiling counter vector: `funcdef_nos`.
- Millicode import tracking: `imported`, `milli_names`, `div_milli`, and `pa_magic_milli`.
- In-thunk static counter `current_thunk_number`, visible at the start of `pa_asm_output_mi_thunk`.

Many helpers mutate operands passed by generated output patterns, for example converting constants into split halves, replacing zero with `%r0`, setting branch length operands, or rewriting condition RTX codes for reversed forms.

## Dependencies

This implementation depends heavily on GCC backend internals and generated PA machine-description artifacts:

- RTL, tree, GIMPLE, DF, reload/LRA, varasm, calls, expr, optabs, final output, branch shortening, and target hook APIs from the included GCC headers.
- PA target macros and predicates from PA headers and generated files, such as `TARGET_64BIT`, `TARGET_PA_20`, `TARGET_SOM`, `TARGET_GAS`, `TARGET_PORTABLE_RUNTIME`, `FUNCTION_ARG_REGNO_P`, `FP_REG_P`, `INT_14_BITS`, `VAL_14_BITS_P`, `PA_SYMBOL_REF_TLS_P`, `SYMBOL_REF_TLS_MODEL`, `read_only_operand`, `function_label_operand`, and address predicate macros.
- Generated insn patterns and attributes from `pa.md`, including many `gen_*` functions, `CODE_FOR_*` reload/builtin patterns, `get_attr_type`, `get_attr_length`, and `insn_default_latency`.
- PA runtime and assembler conventions: HP SOM spaces/subspaces, `.CALLINFO`, `.ENTRY`, `.EXIT`, `.PROCEND`, plabels, DLT/GOT selectors, `$global$`, `$$dyncall`, `_mcount`, `__tls_get_addr`, HP millicode routines (`$$mulI`, `$$divI`, `$$divU`, `$$remI`, `$$remU`, magic div variants), and HPUX quad floating-point library names.

## Risks And Invariants

- Length estimators must match emitted assembly. `pa_adjust_insn_length`, block move/clear length calculators, call length hooks, and branch output routines are tightly coupled; a mismatch can break branch shortening or delay-slot extraction.
- Prologue, epilogue, and `pa_compute_frame_size` must remain synchronized. Comments explicitly warn that frame rounding and layout changes must be made together. Incorrect synchronization affects unwind info, saved-register offsets, and stack safety.
- Frame notes are conditional on `DO_FRAME_NOTES` and manually attached to complex prologue insns. Missing or inaccurate `REG_FRAME_RELATED_EXPR` notes can break unwinding, especially EH return and FP register saves on 32-bit targets.
- `%r1`, `%r19`, `%r22`, `%r26`, `%r27`, `%r31`, `%r2`, and stack frame-marker slots are used as implicit scratch or ABI registers in many output sequences. Long branches and calls rely on these clobbers being valid for the selected ABI mode.
- PIC, SOM, GAS, PA 1.x/2.0, 32-bit/64-bit, portable runtime, and space-register combinations create many specialized paths. Several comments call out assembler/linker limitations and known workaround sequences.
- `pa_emit_move_sequence` and reload hooks rely on scratch-register mode coercion and on recognizing when address reloads must be forced through memory or `%r1`. Errors can produce invalid reloads or unsupported FP/SAR moves.
- Delay-slot handling is fragile: branch output may emit or delete delay-slot insns with `final_scan_insn` and `SET_INSN_DELETED`, insert nops for empty asm hazards, and use nullification. These paths depend on accurate `dbr_sequence_length`, active-insn scanning, and branch direction.
- Function label/plabel handling deliberately avoids assembler/linker arithmetic on plabels. Symbolic constants involving function labels are forced through memory in several paths; relaxing this invariant risks invalid relocations.
- `pa_output_global_address` performs HP-specific rounding for LR selectors and appends `-$global$` in non-PIC data-space references. Incorrect rounding can interact badly with HP optimizing linker transformations.
- Host integer width matters in 64-bit constant materialization and `compute_zdepdi_operands`; the code contains explicit `HOST_BITS_PER_WIDE_INT` handling.

## Unresolved Cross-Chunk References

The line range ends before `pa_asm_output_mi_thunk` completes. The next chunk must cover:

- Remaining thunk cases after the SOM PIC public-function path that starts before line 8827.
- Any thunk `nbytes`, `last_address`, `total_code_bytes`, label/plabel, and `assemble_end_function` handling.

Several functions declared in this chunk are implemented only after line 8827 and are therefore unresolved here, including:

- Reorg and combine support: `pa_reorg`, `pa_combine_instructions`, `pa_can_combine_p`, `forward_branch_p`, `pa_insn_refs_are_delayed`.
- Sibling-call and commutativity hooks: `pa_function_ok_for_sibcall`, `pa_commutative_p`.
- Constructor/destructor and BSS/common output helpers when enabled.
- Function return and argument ABI hooks: `pa_function_value`, `pa_libcall_value`, `pa_function_value_regno_p`, `pa_function_arg_advance`, `pa_function_arg`, `pa_function_arg_boundary`, `pa_arg_partial_bytes`, `pa_callee_copies`, `pa_function_arg_size`, `pa_return_in_memory`, `pa_struct_value_rtx`.
- Section/file-end hooks: `pa_som_asm_init_sections`, `pa_som_tm_clone_table_section`, `pa_select_section`, `pa_elf_select_rtx_section`, `pa_reloc_rw_mask`, `pa_globalize_label`, `pa_file_end`.
- Mode/register/address hooks: `pa_promote_function_mode`, `pa_can_change_mode_class`, `pa_modes_tieable_p`, `pa_hard_regno_nregs`, `pa_hard_regno_mode_ok`, `pa_starting_frame_offset`, `pa_legitimate_constant_p`, `pa_legitimate_address_p`, `pa_legitimize_reload_address`.
- Trampoline, delegitimization, elimination, conditional register usage, C mode suffix/floating-type, function section, atomic fenv, LRA, and frame-pointer hooks.

