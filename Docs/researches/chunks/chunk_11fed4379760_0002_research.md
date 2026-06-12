# Chunk Research: chunk_11fed4379760_0002

Source path: `sources/gcc/gcc/config/i386/i386.cc`
Line range: 9016-18590

## Scope

This chunk covers the end of x86 stack-frame finalization, complete prologue/epilogue expansion, split-stack prologue generation, address decomposition/legitimization, PIC and TLS address handling, assembler operand/address printing, x87 output helpers, mode-switching hooks, LEA/AGU scheduling heuristics, vector and condition-code helpers, indirect call/return thunk output, stack-local allocation helpers, instruction length attribute helpers, pre-reload scheduling dependencies, and the first ABI/type alignment hooks.

The chunk starts in the middle of a frame-layout function and ends just after `iamcu_alignment`, before the rest of the static/data alignment logic.

## APIs and Hooks Defined

- Frame/prologue/epilogue helpers:
  - `ix86_elim_entry_set_got`
  - `gen_frame_set`, `gen_frame_load`, `gen_frame_store`
  - `ix86_emit_outlined_ms2sysv_save`
  - `gen_and2_insn`
  - `ix86_expand_prologue`
  - `ix86_emit_restore_reg_using_pop`, `ix86_emit_restore_reg_using_pop2`
  - `ix86_emit_restore_regs_using_pop`, `ix86_emit_restore_regs_using_pop2`
  - `ix86_emit_leave`
  - `ix86_emit_restore_regs_using_mov`
  - `ix86_emit_restore_sse_regs_using_mov`
  - `ix86_emit_outlined_ms2sysv_restore`
  - `ix86_expand_epilogue`
  - `ix86_output_function_epilogue`
  - `ix86_print_patchable_function_entry`
  - `ix86_output_patchable_area`

- Split stack:
  - `split_stack_prologue_scratch_regno`
  - `ix86_split_stack_guard`
  - `ix86_expand_split_stack_prologue`
  - `ix86_live_on_entry`

- Address and constant legality:
  - `ix86_decompose_address`
  - `ix86_address_cost`
  - `ix86_use_by_pieces_infrastructure_p`
  - `ix86_force_load_from_GOT_p`
  - `ix86_legitimate_constant_p`
  - `ix86_cannot_force_const_mem`
  - `ix86_GOT_alias_set`
  - `legitimate_pic_operand_p`
  - `legitimate_pic_address_disp_p`
  - `ix86_validate_address_register`
  - `ix86_insn_base_reg_class`
  - `ix86_regno_ok_for_insn_base_p`
  - `ix86_insn_index_reg_class`
  - `ix86_legitimate_address_p`
  - `constant_address_p`
  - `legitimize_pic_address`
  - `ix86_legitimize_address`

- TLS:
  - `get_thread_pointer`
  - `ix86_tls_index`
  - `ix86_tls_get_addr`
  - `ix86_tls_module_base`
  - `legitimize_tls_address`
  - `ix86_gpr_tls_address_pattern_p`
  - `ix86_tls_address_pattern_p`
  - `ix86_rewrite_tls_address`

- Delegitimization and debug address recovery:
  - `output_pic_addr_const`
  - `i386_output_dwarf_dtprel`
  - `ix86_pic_register_p`
  - `ix86_delegitimize_tls_address`
  - `ix86_delegitimize_address_1`
  - `ix86_delegitimize_address`
  - `ix86_find_base_term`
  - `ix86_const_not_ok_for_debug_p`

- Assembler output:
  - `put_condition_code`
  - `print_reg`
  - `ix86_print_operand`
  - `ix86_print_operand_punct_valid_p`
  - `ix86_print_operand_address_as`
  - `ix86_print_operand_address`
  - `i386_asm_output_addr_const_extra`
  - `output_387_binary_op`
  - `output_fix_trunc`
  - `output_387_ffreep`
  - `output_fp_compare`
  - `ix86_output_addr_vec_elt`
  - `ix86_output_addr_diff_elt`

- Mode switching and scheduling:
  - `ix86_dirflag_mode_needed`
  - `ix86_avx_u128_mode_needed`
  - `ix86_i387_mode_needed`
  - `ix86_mode_needed`
  - `ix86_mode_after`
  - `ix86_mode_entry`
  - `ix86_mode_exit`
  - `ix86_mode_priority`
  - `emit_i387_cw_initialization`
  - `ix86_emit_mode_set`
  - `ix86_avoid_lea_for_add`
  - `ix86_use_lea_for_mov`
  - `ix86_avoid_lea_for_addr`
  - `ix86_lea_for_add_ok`
  - `ix86_dep_by_shift_count`
  - `ix86_dependencies_evaluation_hook`
  - `ix86_adjust_priority`
  - `ix86_sched_init_global`

- Vector, condition-code, call/return, and ABI helpers:
  - `ix86_vec_interleave_v2df_operator_ok`
  - `ix86_build_const_vector`
  - `ix86_build_signbit_mask`
  - `ix86_convert_const_vector_to_integer`
  - `ix86_get_flags_cc`
  - `ix86_match_ccmode`
  - `ix86_cc_mode`
  - `ix86_match_ptest_ccmode`
  - `ix86_fixed_condition_code_regs`
  - `ix86_cc_modes_compatible`
  - `ix86_fp_comparison_strategy`
  - `ix86_fp_compare_code_to_integer`
  - `ix86_zero_extend_to_Pmode`
  - `ix86_call_use_plt_p`
  - `ix86_ifunc_ref_local_ok`
  - `ix86_nopic_noplt_attribute_p`
  - indirect branch/return output helpers
  - `assign_386_stack_local`
  - `ix86_instantiate_decls`
  - `ix86_rip_relative_addr_p`
  - `memory_address_length`
  - `ix86_attr_length_immediate_default`
  - `ix86_attr_length_address_default`
  - `ix86_attr_length_vex_default`
  - `ix86_static_rtx_alignment`
  - `ix86_constant_alignment`
  - `ix86_is_empty_record`
  - `ix86_warn_parameter_passing_abi`
  - `ix86_get_multilib_abi_name`
  - `iamcu_alignment`

## Control Flow

The opening fragment completes stack-frame finalization. It computes maximum stack-slot alignment, opportunistically removes a frame pointer and stack realignment for eligible leaf functions, rewrites debug references from hard frame pointer to stack pointer when frame-pointer removal happens late, updates `crtl` stack-alignment fields, and recomputes frame layout when decisions change.

`ix86_expand_prologue` is the central prologue emitter. It skips naked functions, finalizes stack frame flags, initializes `cfun->machine->fs` CFA/SP/FP state, handles 32-bit `ms_hook_prologue`, static-chain stack setup, DRAP-based realignment, integer and SSE callee-save emission, red-zone use, stack probing/allocation, stack clash checks, MS-to-SysV save stubs, frame-pointer setup, and SEH/prologue scheduling barriers. Most emitted insns are annotated with `RTX_FRAME_RELATED_P` and CFA notes so unwind info tracks the synthetic frame state.

`ix86_expand_epilogue` mirrors the prologue by restoring SSE and integer registers, deciding between MOV, POP, POP2/POPP, LEAVE, and outlined MS-to-SysV restore stubs, handling EH return and callee-popped arguments, restoring DRAP and stack pointer state, emitting normal, interrupt, indirect, or argument-popping returns, and finally restoring `m->fs` to the saved prologue state for later epilogues. The MOV-vs-POP path is controlled by EH, SEH, APX PPX, shrink wrapping, frame-pointer state, target tuning, and stack-pointer validity.

Split-stack control flow emits a guard check before the normal prologue. `ix86_expand_split_stack_prologue` compares the current or adjusted stack pointer against the thread split-stack guard, calls `__morestack` or `__morestack_large_model` when needed, passes allocation and argument-copy sizes in ABI-specific locations, handles static-chain preservation and varargs pointer setup, and labels the fast path for enough-stack cases.

Address handling flows through `ix86_decompose_address`, which normalizes RTL into base/index/displacement/scale/segment fields. `ix86_legitimate_address_p` then validates register classes, mode consistency, segment override constraints, scale encodings, PIC/TLS displacements, immediate ranges, and x32 sign-extension hazards. `ix86_legitimize_address`, `legitimize_pic_address`, and `legitimize_tls_address` transform noncanonical symbolic, PIC, TLS, shift, multiply, and plus forms into legal RTL before later printing or recognition.

Printing is layered. `ix86_print_operand` decodes modifier characters, delegates register names to `print_reg`, delegates memory references to `ix86_print_operand_address_as`, and uses `output_pic_addr_const` or `output_addr_const` for symbolic constants. `ix86_print_operand_address_as` reuses address decomposition, chooses segment prefixes, RIP-relative forms, addr32 forms, AT&T vs Intel syntax, VSIB and LEA address variants, and displacement/index/base formatting.

Mode-switching hooks classify every instruction with respect to the x86 direction flag, AVX upper-128 state, and i387 control word state. The target emits `cld`, `vzeroupper`, or x87 control-word initialization when optimizer mode-switching requires a transition.

The LEA/AGU heuristic code scans nearby instructions and predecessor/successor blocks to estimate non-AGU definition distance and address-generation use distance. It decides whether to split LEA-like address arithmetic into ADD/MOV/SHIFT sequences or prefer LEA, with special handling for Bonnell, size optimization, PIC legality, and flag-preserving ADD-to-LEA transformations.

The latter part of the chunk handles condition-code mode selection and matching, indirect call/return thunk emission for retpoline/SLS/call instrumentation policies, stack-local scratch slot allocation, instruction length estimation for immediates/addresses/VEX prefixes, and pre-reload scheduling constraints for likely-spilled argument/return registers.

## State and Data Mutated

- `cfun->machine->fs` is a central mutable frame-state model. It tracks CFA register/offset, SP offset and validity, FP validity/offset, realignment state, DRAP validity, APX PPX use, red-zone offset, and queued restore notes.
- `cfun->machine->frame` supplies frame layout offsets such as `stack_pointer_offset`, `reg_save_offset`, `sse_reg_save_offset`, `hard_frame_pointer_offset`, and realignment offsets.
- `crtl` fields are read and updated for stack realignment, DRAP, argument popping, static stack size, EH return, profiling, alloca, shrink wrapping, return RTL, stack alignment, and split-stack argument sizes.
- Global/static GTY roots in this chunk include `split_stack_fn`, `split_stack_fn_large`, `ix86_tls_index_symbol`, `ix86_tls_symbol`, and `ix86_tls_module_base_symbol`.
- `ix86_GOT_alias_set` lazily creates and caches a unique alias set for GOT memory.
- Indirect branch output mutates `indirectlabelno`, `indirect_thunk_needed`, `indirect_thunks_used`, `indirect_return_needed`, and `indirect_return_via_cx`.
- Stack-local allocation maintains the `ix86_stack_locals` linked list of `stack_local_entry` objects and later instantiates their RTL.
- Several paths emit diagnostics (`sorry`, `error`, `warning`, `output_operand_lossage`) and sometimes mutate function machine fields afterward to suppress duplicate diagnostics.
- Scheduling hooks temporarily modify or depend on global recognizer state such as `recog_data`, `which_alternative`, `current_sched_info`, `targetm.sched`, and region scheduling metadata.

## Dependencies

This chunk depends heavily on GCC RTL construction and analysis APIs: `emit_insn`, `emit_jump_insn`, `emit_move_insn`, `gen_rtx_*`, `gen_*` machine patterns, `copy_to_*_reg`, `force_reg`, `force_operand`, `single_set`, `PATTERN`, `REG_NOTES`, `df_*`, `note_stores`, and iterator helpers over subrtxes.

It uses x86 target predicates, macros, and generated attributes from adjacent files and earlier parts of `i386.cc`, including `TARGET_*` feature predicates, `ix86_tune`, `ix86_cmodel`, `ix86_isa_flags`, register-number predicates, ABI register tables, `ix86_save_reg`, `choose_baseaddr`, `pro_epilogue_adjust_stack`, CFA note helpers, stack-realignment flags, TLS model constants, UNSPEC values, and machine description functions such as `get_attr_type`, `get_attr_addr`, and generated `gen_*` patterns.

Platform-specific dependencies include Mach-O PIC helpers, PE-COFF import/legitimization hooks, VxWorks GOTOFF behavior, SEH epilogue/prologue restrictions, x32 address-size hazards, GNU TLS dialect choices, APX PUSH2/POP2/PPX support, retpoline/indirect thunk helpers, SLS hardening flags, CET/control-flow protection, and assembler feature macros.

The ABI/type hooks at the end depend on tree-level GCC state such as `CUMULATIVE_ARGS`, `TYPE_EMPTY_P`, `TRANSLATION_UNIT_WARN_EMPTY_P`, `TYPE_MODE`, `TYPE_USER_ALIGN`, `TYPE_ATOMIC`, `TREE_PUBLIC`, `current_function_decl`, `get_ultimate_context`, and `int_size_in_bytes`.

## Risks and Edge Cases

- Prologue/epilogue correctness is high risk because emitted instructions, CFA notes, SEH restrictions, DRAP restoration, red-zone usage, stack probes, APX push/pop variants, EH returns, and split-stack entry code must agree exactly with the abstract frame state.
- The chunk contains many late decisions about frame-pointer removal and stack realignment. Incorrect dataflow recomputation or debug-insn rewriting can produce wrong unwind/debug information even if executable code works.
- Outlined MS-to-SysV save/restore stubs rely on exact `xlogue_layout` offsets, live-register assumptions, and stub selection. Tail-call restore stubs have strict assertions on SP/FP/DRAP state.
- Split-stack support rejects some 32-bit fastcall/thiscall/regparm nested-function cases. These diagnostics are target-ABI constraints rather than generic failures.
- PIC and TLS legality is especially platform-sensitive. Incorrect UNSPEC classification can cause invalid relocations, missed GOT loads, broken TLS relaxation, or impossible inline-asm references.
- x32 address printing and validation guard against sign-extension of 32-bit displacements. Missing `addr32` emission can silently generate invalid addresses.
- `ix86_print_operand` has many modifier-specific paths. Bad modifier use reports operand lossage, but wrong mode assumptions can still produce assembler syntax that only fails downstream.
- The LEA/AGU optimization scans across basic-block boundaries and scheduling regions using heuristics. It saves/restores recognizer state in some paths; missed restoration or stale dataflow can perturb scheduling decisions.
- Mode-switching around AVX upper registers depends on ABI clobber knowledge. Incorrect classification can insert unnecessary `vzeroupper` or omit one where transition penalties or ABI expectations matter.
- Indirect branch and return output combines retpoline thunk policy, SLS hardening, notrack prefixes, no-PLT GOT calls, and SEH nop insertion. These paths are security-sensitive and assembler-sensitive.

## Unresolved Cross-Chunk References

- The chunk begins inside the stack-frame finalization logic. The opening variables and earlier decisions for `stack_realign`, `incoming_stack_boundary`, `recompute_frame_layout_p`, `ix86_find_max_used_stack_alignment`, and `ix86_frame_pointer_required` are defined in the prior chunk.
- Many helper functions used by prologue/epilogue emission are outside this range, including save-register emitters, CFA queue helpers, `choose_baseaddr`, `sp_valid_at`, `ix86_finalize_stack_frame_flags`, and the full frame-layout computation.
- Generated machine-description patterns and attributes referenced through `gen_*`, `get_attr_*`, predicates, constraints, and UNSPEC constants are defined outside this source slice.
- The TLS functions are visible only as a middle slice of the larger target TLS implementation; some surrounding policy definitions, TLS dialect target masks, and local-dynamic name tracking are outside this chunk.
- Retpoline and thunk naming/output helpers such as `indirect_thunk_name`, `indirect_thunk_need_prefix`, and `output_indirect_thunk` are referenced here but implemented earlier or elsewhere.
- `ix86_class_likely_spilled_p` is forward-declared in this chunk but implemented after the chunk, so the scheduling-priority and argument-motion logic depends on a later definition.
- The final ABI section ends before the rest of variable/data alignment hooks, so `iamcu_alignment` is only the start of a larger alignment-policy cluster continued in the next chunk.
