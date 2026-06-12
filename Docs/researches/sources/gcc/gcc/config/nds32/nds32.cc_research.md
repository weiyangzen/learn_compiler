# Research: sources/gcc/gcc/config/nds32/nds32.cc

## Purpose
`nds32.cc` is the main GCC backend implementation file for the Andes NDS32 target. It turns the architectural policy declared in `nds32.h` into executable target hooks, helper routines, prologue/epilogue emission, address legality checks, option override logic, builtin wiring, and assembler output behavior. It is the operational center of the port: GCC calls into this file during argument lowering, register allocation, RTL expansion, reload/LRA, assembly printing, and final target initialization.

## Important APIs/data structures
- `struct machine_function`: per-function state attached to `cfun`, including stack layout sizes, saved-register ranges, varargs save area, EH return state, naked/no-prologue markers, and `strict_aligned_p` for phase-sensitive address validation.
- `nds32_cumulative_args` state is consumed by argument hooks such as `nds32_function_arg`, `nds32_function_arg_advance`, and `nds32_setup_incoming_varargs`.
- Static backend tables include `nds32_intrinsic_register_names`, cache-control name tables, and register allocation ordering data.
- Stack and frame helpers include `nds32_init_machine_status`, `nds32_compute_stack_frame`, `nds32_emit_stack_push_multiple`, `nds32_emit_stack_pop_multiple`, `nds32_emit_stack_v3push`, `nds32_emit_stack_v3pop`, `nds32_emit_load_gp`, and `nds32_emit_adjust_frame`.
- Calling-convention hooks include `nds32_function_arg`, `nds32_must_pass_in_stack`, `nds32_arg_partial_bytes`, `nds32_function_arg_advance`, `nds32_function_arg_boundary`, `nds32_function_value`, `nds32_libcall_value`, `nds32_function_value_regno_p`, and `nds32_return_in_memory`.
- Addressing and constant hooks include `nds32_legitimate_address_p`, `nds32_legitimize_address`, `nds32_legitimate_constant_p`, `nds32_delegitimize_address`, and `nds32_cannot_force_const_mem`.
- Assembly/output hooks include `nds32_asm_function_prologue`, `nds32_asm_output_mi_thunk`, `nds32_asm_file_start`, `nds32_asm_file_end`, `nds32_print_operand`, `nds32_print_operand_address`, and `nds32_encode_section_info`.
- Option/builtin setup surfaces include `nds32_option_override`, `nds32_register_passes`, `nds32_init_builtins`, `nds32_builtin_decl`, `nds32_expand_builtin`, and `nds32_init_libfuncs`.
- Target hook binding is finalized at the end of the file via `#define TARGET_* ...` and `struct gcc_target targetm = TARGET_INITIALIZER;`.

## Control flow
- GCC creates function-local backend state through `nds32_init_machine_status`, which zero-initializes policy flags and frame-related state in `machine_function`.
- During function compilation, `nds32_compute_stack_frame` derives the concrete frame layout from ABI rules, register liveness, EH return needs, PIC state, varargs usage, and floating-point save requirements. Later prologue/epilogue expanders consume that computed layout.
- Before RTL expansion, `nds32_expand_to_rtl_hook` flips `strict_aligned_p` so later address checks become stricter and avoid introducing unaligned target addresses during RTL optimization.
- `nds32_register_passes` injects target-specific RTL passes before IRA and after `mach`, so the backend can run NDS32-specific optimizations such as fp-as-gp handling and relaxation-related work.
- During argument lowering, GCC repeatedly calls `nds32_function_arg` and `nds32_function_arg_advance`; the code branches by hard-float vs soft-float ABI, named vs unnamed arguments, and whether values must fit entirely in FPRs/GPRs or partially spill to the stack.
- During frame elimination and returns, hooks like `nds32_can_eliminate`, `nds32_initial_elimination_offset`, `nds32_expand_prologue`, `nds32_expand_epilogue`, `nds32_can_use_return_insn`, and V3 push/pop variants decide whether the function can use compact return sequences or needs full frame motion.
- Address validation flows through `nds32_legitimate_address_p`, which switches on RTL shape (`REG`, `SYMBOL_REF`, `CONST`, `POST_MODIFY`, `POST_INC`, `PLUS`, `LO_SUM`) and further branches on mode, PIC/TLS, code model, indirect-call-table model, reload/LRA phase, and strict alignment.
- Assembly generation begins with `nds32_asm_file_start`, emits function-level markers through prologue/epilogue hooks, prints operands through operand printers, and ends with `nds32_asm_file_end`.
- At startup, target initialization happens by macro-binding every relevant `TARGET_*` hook to NDS32 implementations, then publishing `targetm`.

## Dependencies
- GCC core backend headers: `rtl.h`, `tree.h`, `backend.h`, `target.h`, `emit-rtl.h`, `recog.h`, `optabs.h`, `varasm.h`, `calls.h`, `explow.h`, `expr.h`, `tm_p.h`, and `target-def.h`.
- Register and dataflow services: `df.h`, `regs.h`, `call_used_or_fixed_reg_p`, `df_regs_ever_live_p`, `reg_renumber`, reload/LRA state, and register notes like `REG_NORETURN`.
- GCC pass infrastructure via `tree-pass.h`, `opt_pass`, `register_pass`, and pass-positioning enums.
- GCC target helper defaults such as `default_encode_section_info`, `default_file_start`, `default_promote_function_mode_always_promote`, and `default_can_output_mi_thunk_no_vcall`.
- External NDS32-specific implementations not shown here but invoked from this file, including builtin expansion helpers, relaxation/address-cost implementations, TLS/PIC/ICT legitimization helpers, ISR utilities, and target-specific passes.
- The macro and ABI contract from `nds32.h`, which defines register numbering, code-model predicates, ABI toggles, register classes, and numerous macros this file relies on.

## Integration points
- GCC’s generic argument and return-value lowering pipeline integrates through the `TARGET_FUNCTION_ARG*`, `TARGET_RETURN_IN_MEMORY`, and `TARGET_FUNCTION_VALUE*` hook bindings.
- The register allocator and reload/LRA phases integrate through `TARGET_CONDITIONAL_REGISTER_USAGE`, register priority/cost hooks, address legality hooks, and frame elimination logic.
- RTL expansion and final instruction layout integrate through `TARGET_EXPAND_TO_RTL_HOOK`, `ADJUST_INSN_LENGTH`, prologue/epilogue expanders, and target-specific inserted passes.
- The assembler printer integrates through file-start/end hooks, operand printers, thunk emission, label globalization, and custom address-constant printing.
- GCC attribute and pragma handling integrates through attribute merge/insert hooks and option pragma parsing.
- Builtins and runtime library lowering integrate through `TARGET_INIT_BUILTINS`, `TARGET_BUILTIN_DECL`, `TARGET_EXPAND_BUILTIN`, and `TARGET_INIT_LIBFUNCS`.
- Section/relocation handling integrates through `nds32_encode_section_info`, which marks read-only symbol references so later address checks and code-model decisions can distinguish rodata-based accesses.

## Risks
- The file centralizes many ABI decisions; a change in stack-frame computation, register-save range calculation, or varargs offsets can silently break calling convention compatibility.
- `nds32_legitimate_address_p` is phase-sensitive and code-model-sensitive. Mistakes around `reload_completed`, `lra_in_progress`, `flag_pic`, TLS, or rodata tagging can produce illegal RTL that only fails late in assembly or link stages.
- Hard-float and soft-float paths intentionally diverge for both argument passing and return-value selection. Any partial update risks ABI skew between front-end lowering, libcall lowering, and generated assembly.
- V3 push/pop, ISR handling, naked/no-prologue attributes, and sibling-call restrictions interact in nontrivial ways. Incorrect gating can emit invalid control-flow epilogues.
- The target binds a large number of hooks in one file. Missing one hook update after changing data structures or invariants can leave generic GCC behavior inconsistent with NDS32 expectations.
- Inline-asm adjustment around `$r15/$ta` clobbering depends on command-line policy; a mismatch between constraint usage and automatic clobber insertion can miscompile inline assembly.

## Test/build signals
- The file itself provides internal debugging/inspection signals through verbose prologue comments (`BEGIN PROLOGUE`, `END PROLOGUE`, register liveness dumps, attribute dumps), which are useful when inspecting generated assembly.
- Build-time integration signals include successful compilation of the backend with all `TARGET_*` hooks bound and no missing external helper symbols.
- Functional validation should focus on compiling representative NDS32 cases that stress:
  - soft-float vs hard-float argument passing and return values
  - varargs and partial register passing
  - PIC/TLS and small/medium/large code models
  - nested functions/trampolines
  - ISR/naked/no-prologue attributes
  - prologue/epilogue generation, including V3 push/pop paths
- Regressions are likely to surface as reload/LRA failures, assembler operand/address rejection, incorrect DWARF/unwind behavior, or ABI mismatches in generated call sequences.
