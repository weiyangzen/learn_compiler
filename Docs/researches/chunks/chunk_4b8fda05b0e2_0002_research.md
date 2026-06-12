# Chunk Research: chunk_4b8fda05b0e2_0002

Source path: `sources/gcc/gcc/config/riscv/riscv.cc`  
Line range: 8770-16520

## Scope Summary

This chunk covers the main RISC-V backend target hook implementation from the tail of register-save selection through the final `targetm` initializer. It includes frame layout computation, prologue and epilogue expansion, shrink wrapping, scheduler hooks, assembly file/function emission, option override and per-function target switching, register and mode legality hooks, vectorization hooks, mode-switching hooks for VXRM/FRM, function multiversioning dispatch generation, hardware address sanitizer tagging support, CRC expansion, constant-operation synthesis, and the hook macro bindings.

The chunk begins inside the tail of `riscv_save_reg_p`, so the initial save-register predicates are partly outside this line range. It ends after `struct gcc_target targetm = TARGET_INITIALIZER;` and the generated-header include.

## APIs And Hook Implementations

- Frame and unwind support:
  - `riscv_avoid_multi_push`, `riscv_use_multi_push`, `riscv_avoid_save_libcall`, `riscv_use_save_libcall`
  - `riscv_compute_frame_info`, `riscv_initial_elimination_offset`, `riscv_return_addr`, `riscv_set_return_address`
  - `riscv_save_reg`, `riscv_restore_reg`, `riscv_for_each_saved_reg`, `riscv_for_each_saved_v_reg`
  - `riscv_expand_prologue`, `riscv_expand_epilogue`, `riscv_epilogue_uses`, `riscv_can_use_return_insn`
  - shrink-wrap hooks: `riscv_get_separate_components`, `riscv_components_for_bb`, `riscv_process_components`, prologue/epilogue component emitters, and handled-component marking.
- Zcmp, save/restore, and stack-clash helpers:
  - `riscv_save_libcall_count`, `riscv_multi_push_*_count`, `riscv_adjust_*_cfi_*`, `riscv_gen_multi_push_pop_insn`, `riscv_gen_multi_pop_insn`
  - `riscv_first_stack_step`, `riscv_allocate_and_probe_stack_space`, `riscv_allocate_and_probe_stack_loop`, `riscv_v_adjust_scalable_frame`
  - `riscv_gen_gpr_save_insn`, `riscv_gpr_save_operation_p`, `riscv_zcmp_valid_stack_adj_bytes_p`
- Register, mode, and cost hooks:
  - `riscv_secondary_memory_needed`, `riscv_register_move_cost`, `riscv_hard_regno_nregs`, `riscv_hard_regno_mode_ok`, `riscv_modes_tieable_p`, `riscv_class_max_nregs`
  - `riscv_memory_move_cost`, `riscv_slow_unaligned_access`, `riscv_can_change_mode_class`, `riscv_constant_alignment`, `riscv_promote_function_mode`
  - `riscv_function_value_regno_p`, `riscv_get_raw_result_mode`, `riscv_bitint_type_info`, `riscv_c_mode_for_floating_type`
- Scheduling hooks:
  - `riscv_issue_rate`, `riscv_sched_init`, `riscv_sched_variable_issue`, `riscv_sched_reorder`, `riscv_sched_adjust_cost`, `riscv_sched_can_speculate_insn`
  - vector configuration cache state is held in the file-scope `last_vconfig`.
- Assembly and object emission:
  - `riscv_emit_attribute`, `riscv_declare_function_name`, `riscv_declare_function_size`, `riscv_asm_output_alias`, `riscv_asm_output_external`, `riscv_file_start`, `riscv_file_end`, `riscv_output_mi_thunk`
  - emits `.attribute`, `.variant_cc`, `.option arch`, `.option norelax`, GNU property notes for Zicfilp/Zicfiss, and RTL-generated C++ thunks.
- Option and function-attribute handling:
  - `riscv_override_options_internal`, `riscv_option_override`, `riscv_save_restore_target_globals`, `riscv_option_restore`, `riscv_option_save`, `riscv_option_print`
  - `riscv_set_current_function`, `riscv_merge_decl_attributes`, `riscv_function_ok_for_sibcall`, `riscv_get_interrupt_type`
- Vector and scalar language hooks:
  - vector mode support, mask mode, alignment, misalignment, array mode, preferred SIMD mode, related mode, permutation expansion, zero-call-used-regs, vectorization cost creation, and preferred else values.
  - scalar support for HFmode/BFmode, float evaluation method, `_FloatN`, libgcc floating-mode support, and libfunc initialization for HF/BF arithmetic and comparisons.
- Mode switching:
  - `riscv_emit_mode_set`, `riscv_mode_needed`, `riscv_mode_after`, `riscv_mode_entry`, `riscv_mode_exit`, and `riscv_mode_priority`
  - entity-specific helpers for VXRM and FRM, including dynamic FRM backup/restoration around calls.
- Function multiversioning:
  - `parse_features_for_version`, `compare_fmv_features`, `riscv_same_function_versions`, `riscv_compare_version_priority`, `riscv_check_target_clone_version`, `riscv_mangle_decl_assembler_name`
  - dispatcher/resolver generation via `add_condition_to_bb`, `dispatch_function_versions`, `make_resolver_func`, `riscv_generate_version_dispatcher_body`, `riscv_get_function_versions_dispatcher`.
- Expanders and utilities:
  - saturation arithmetic/truncation expanders: `riscv_expand_usadd`, `riscv_expand_ssadd`, `riscv_expand_ussub`, `riscv_expand_sssub`, `riscv_expand_usmul`, `riscv_expand_ustrunc`, `riscv_expand_sstrunc`
  - CRC expanders: `expand_crc_using_clmul`, `expand_reversed_crc_using_clmul`
  - constant operation synthesis: `synthesize_ior_xor`, `synthesize_and`, `synthesize_add`, `synthesize_add_extended`
  - CFI/shadow-stack predicates: `is_zicfiss_p`, `is_zicfilp_p`, `need_shadow_stack_push_pop_p`
  - prefetch and hardware address sanitizer hooks: `riscv_prefetch_cookie`, `riscv_prefetch_offset_address_p`, `riscv_can_tag_addresses`, `riscv_memtag_tag_bitsize`.

## Control Flow

Frame layout is computed by `riscv_compute_frame_info`. It first mirrors mid-end outgoing-argument sizing, determines whether interrupt handlers need a temporary register saved, resets `cfun->machine->frame`, builds GPR/FPR/vector save masks, decides whether save/restore libcalls or Zcmp multi-push can cover the GPR save area, accounts for interrupt CSR save space, then lays out outgoing arguments, locals, vector saves, FPR saves, GPR saves, varargs, pretend args, and final total frame size. The layout order is consumed later by elimination offsets and prologue/epilogue expansion.

Prologue expansion prefers Zcmp multi-push over save/restore libcalls, then handles T-Head interrupt pushes, ordinary GPR/FPR saves, frame-pointer setup, vector-register saves, scalable vector frame adjustment, and constant stack allocation with optional stack-clash probing. The code temporarily clears `frame->mask` or adjusts `frame->fmask` while parts of the save set are handled by multi-push or libcalls, then restores the original masks before leaving.

Epilogue expansion reverses the prologue with several return styles: normal return, sibcall return, and exception return. It handles dynamic stack allocations through the hard frame pointer, computes `step1`, `step2`, libcall size, and multi-pop size, restores vector/FPR/GPR saves, handles T-Head interrupt pop accounting, emits final stack adjustments with CFA notes, optionally uses Zcmp `popret` or save/restore restore-return libcalls, applies EH stack adjustment, checks shadow-stack return addresses, and finally emits normal, sibcall, or interrupt returns.

Shrink wrapping is intentionally conservative. It refuses separate wrapping when save/restore libcalls, interrupt handlers, or nonconstant GPR offsets are present. It only exposes saved GPR/FPR components whose stack offsets are small immediate operands and never separately wraps hard FP or RA.

Scheduler control flow records a simple last vector configuration in `riscv_sched_variable_issue` when an issued instruction has static AVL/vtype data. `riscv_sched_reorder` currently returns immediately before the ready-queue swap logic, so the compatibility scan below that early return is dead in this chunk. Cost adjustment only applies to vector code under selected microarchitectures, and LMUL latency scaling is gated by `TARGET_ADJUST_LMUL_COST`.

Option override first enforces ISA/ABI relationships, then derives tuning, alignment, vector chunk size, stack-protector guard settings, stack-clash parameters, and default GCC target-option nodes. Per-function target switching restores function-specific options, reinitializes machine modes, and swaps saved target globals only when the current declaration changes.

Function multiversioning builds feature masks by temporarily restoring default target options, parsing a version string, and restoring the previous options. Dispatchers are sorted by priority, mask length, popcount, and bit order, then each resolver basic block tests whether required feature bits are absent from the inverted runtime feature mask. The generated resolver calls `__init_riscv_feature_bits` directly because IFUNC resolvers run before constructors.

The final section is macro binding rather than executable control flow: it assigns the functions defined in this and earlier chunks to GCC target hooks, then instantiates `targetm`.

## State And Side Effects

- `cfun->machine->frame` is the central mutable frame-layout state. Fields touched here include `mask`, `fmask`, `vmask`, `save_libcall_adjustment`, `multi_push_adj_base`, `multi_push_adj_addi`, `frame_pointer_offset`, `hard_frame_pointer_offset`, `arg_pointer_offset`, `gp_sp_offset`, `fp_sp_offset`, `v_sp_offset_top`, `v_sp_offset_bottom`, and `total_size`.
- `cfun->machine` function-local flags are read and mutated for naked functions, interrupt handlers, interrupt mode, attribute checking, dynamic FRM state, call-state tracking, static-FRM tracking, and separately shrink-wrapped registers.
- Global and target-option state is intentionally mutated during option override and target-version parsing: `target_flags`, `global_options`, `global_options_set`, `target_option_default_node`, `target_option_current_node`, `tune_param`, `riscv_microarchitecture`, `riscv_vector_chunks`, `riscv_bytes_per_vector_chunk`, `riscv_slow_unaligned_access_p`, `riscv_vector_unaligned_access_p`, `riscv_stack_boundary`, and stack-protector guard globals.
- Assembly emission writes directly to `asm_out_file`; file-end emission may switch to `.note.gnu.property`.
- Prologue/epilogue routines emit RTL instructions, frame notes, CFA notes, stack probes, barriers, shadow-stack push/pop/checks, and interrupt returns.
- Trampoline initialization writes generated instruction words and data into the trampoline memory object and emits a clear-cache call.
- Function multiversioning creates and mutates GIMPLE CFGs, temporary variables, resolver decls, ifunc aliases, cgraph nodes, and symbol names.
- Vector zero-call-used-regs may emit vsetvl and vector moves; it reports a hard `sorry` if it cannot find a GPR to hold VL.

## Dependencies

This chunk depends on RISC-V backend definitions and helpers outside the range, including register-number constants, masks, ABI helpers, target predicates, vector helpers, tuning tables, instruction generators from machine descriptions, and many macros such as `TARGET_ZCMP`, `TARGET_SAVE_RESTORE`, `TARGET_VECTOR`, `TARGET_ZICFISS`, `GP_REG_FIRST`, `V_REG_FIRST`, `UNITS_PER_WORD`, `UNITS_PER_V_REG`, `RISCV_PROLOGUE_TEMP`, `MULTI_PUSH_GPR_MASK`, and `ZCMP_*`.

GCC middle-end and RTL dependencies include `cfun`, `crtl`, `df_regs_ever_live_p`, `function_abi_aggregator`, `rtx`, `rtx_insn`, `emit_insn`, `emit_jump_insn`, `gen_rtx_*`, `REG_NOTES`, `RTX_FRAME_RELATED_P`, `poly_int64`, `sbitmap`, `basic_block`, `edge`, GIMPLE builders, cgraph APIs, target-option save/restore APIs, and target hook declarations.

External codegen dependencies include the generated instruction patterns and predicates referenced by names such as `gen_add3_insn`, `gen_sub3_insn`, `gen_gpr_restore`, `gen_riscv_mret`, `gen_sspush`, `gen_sspopchk`, `code_for_gpr_multi_push_*`, `code_for_pred_*`, `gen_riscv_clmul_*`, and T-Head helper functions such as `th_int_get_mask`, `th_mempair_*`, and `th_int_adjust_cfi_prologue`.

Vector-specific behavior depends heavily on the `riscv_vector` namespace for mode classification, tuple/subpart handling, vsetvl emission, costing, masks, permutation expansion, feature verification, and function-specific vector code generation.

Function multiversioning depends on feature-bit parsing and runtime support outside this chunk: `riscv_process_target_version_str`, `riscv_minimal_hwprobe_feature_bits`, `get_target_version`, `RISCV_FEATURE_BITS_LENGTH`, `__riscv_feature_bits`, and `__init_riscv_feature_bits`.

## Risks And Edge Cases

- The chunk starts inside `riscv_save_reg_p`, so the complete predicate for deciding saved registers must be reconstructed with the previous chunk. This matters because all frame masks depend on that predicate.
- Prologue and epilogue temporarily mutate `frame->mask` and `frame->fmask`. Any early exit or future insertion in those regions must restore the masks correctly or later unwinding/restoration logic can diverge from the computed frame layout.
- Zcmp multi-push has special handling for the invalid `{s0-s10}` grouping by widening to `{s0-s11}`. Mask/count changes here affect stack size, CFI, and FPR placement in reserved space.
- Interrupt handlers have extra save rules and CSR/FCSR save paths. These paths share `RISCV_PROLOGUE_TEMP_REGNUM` with large-frame and CSR handling, so register liveness and mask accounting are fragile.
- Stack-clash probing emits barriers to preserve page-probe invariants. Removing or reordering those barriers can create asynchronous-signal unsafe stack gaps.
- Vector save/restore adjusts the stack one vector register at a time and may use scalable `poly_int64` sizes. Several paths require `to_constant()` after earlier checks; wrong assumptions about scalable values can ICE.
- `riscv_sched_reorder` contains unreachable queue-reordering code after an unconditional `return riscv_issue_rate ();`. If this is intentional, the comments overstate active behavior; if not, vector vsetvl reduction is disabled.
- `riscv_set_current_function` uses `new_tree` after deriving it from function-specific target state. The early-return and default-node cases rely on earlier option machinery guaranteeing a non-null target option when restoration is needed.
- Trampoline generation hand-encodes instructions and has separate Zicfilp and endian paths. Any change in trampoline sizes or offsets must keep `TRAMPOLINE_CODE_SIZE`, pointer fields, and cache flushing synchronized.
- Function multiversioning's `add_condition_to_bb` tests `(runtime_mask_complement & required_features) == 0` over all feature-bit words. The inverted mask convention is non-obvious and must match `dispatch_function_versions`.
- Saturating arithmetic expanders rely on Xmode extension, bit tricks, and precise signedness. Comment names for some functions mention the wrong standard-name family (`ssadd`/`usadd` where the function implements sub), so the implementation should be trusted over those comments.
- Hardware address tagging is enabled only for RV64 plus a pointer-masking extension, with a fixed libsanitizer tag size of 8 bits. Runtime/ABI support is assumed elsewhere.
- Constant-operation synthesis compares against estimated constant-load budgets. Targets with new bitmanip or rotate costs may need retuning to avoid pessimal expansion.

## Unresolved Cross-Chunk References

- The beginning of `riscv_save_reg_p` and earlier target helpers, address handling, ABI argument/return handling, builtin setup, cost functions, macro-fusion predicates, and many constants are defined before line 8770.
- The target hook table binds many functions not visible in this chunk, including `riscv_legitimize_address`, `riscv_rtx_costs`, `riscv_address_cost`, `riscv_insn_cost`, `riscv_va_start`, `riscv_return_in_memory`, argument-passing hooks, builtin hooks, section-selection hooks, and warning/attribute tables.
- Generated instruction functions and recognizer attributes used here come from `.md` files and generated headers, not from this source chunk.
- T-Head interrupt and mempair helpers are used but not defined here; their exact mask semantics and CFI layout must be checked in adjacent/backend files.
- The runtime shape of `__riscv_feature_bits` and the implementation of `__init_riscv_feature_bits` are external to this source file, so multiversion dispatch correctness depends on another runtime component.
- The final include `gt-riscv.h` supplies generated GTY/GC metadata and is outside the line range.
