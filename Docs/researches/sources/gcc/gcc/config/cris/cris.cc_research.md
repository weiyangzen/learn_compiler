# Research: sources/gcc/gcc/config/cris/cris.cc

## Purpose
This file is the CRIS backend implementation body for GCC target hooks. It binds the CRIS machine description to GCC's generic backend through `targetm` hooks, defines a CRIS-specific RTL optimization pass, and implements low-level behaviors such as operand printing, address validation, option normalization, prologue/epilogue expansion, calling convention hooks, trampoline emission, and target-specific libfunc setup.

## Important APIs/data structures
- `struct machine_function`: per-function state carrying `needs_return_address_on_stack`, `stdarg_regs`, and `return_type`. It is allocated by `cris_init_machine_status` and consumed mainly by frame/varargs logic.
- `struct gcc_target targetm = TARGET_INITIALIZER;`: the target hook table populated by `#define TARGET_* ...` bindings near the top of the file.
- `pass_cris_postdbr_cmpelim`: an `rtl_opt_pass` that runs after delayed-branch reorg when both delayed branches and compare elimination are enabled.
- Addressing helpers:
  `cris_base_p`, `cris_index_p`, `cris_base_or_autoincr_p`, `cris_bdap_index_p`, `cris_biap_index_p`, `cris_legitimate_address_p`, and `cris_reload_address_legitimized`.
- ABI/frame helpers:
  `cris_return_addr_rtx`, `cris_initial_elimination_offset`, `cris_expand_prologue`, `cris_expand_epilogue`, `cris_setup_incoming_varargs`, `cris_function_arg`, `cris_function_incoming_arg`, and `cris_function_arg_advance`.
- Assembly/output helpers:
  `cris_print_operand`, `cris_print_operand_address`, `cris_asm_output_case_end`, `cris_asm_output_ident`, `cris_asm_output_mi_thunk`, `cris_asm_output_symbol_ref`, and `cris_asm_output_label_ref`.
- Cost/constraint hooks:
  `cris_preferred_reload_class`, `cris_spill_class`, `cris_register_move_cost`, `cris_memory_move_cost`, `cris_select_cc_mode`, `cris_cc_modes_compatible`, and `cris_md_asm_adjust`.

## Control flow
- File initialization begins with CRIS-specific hook registration. The file includes GCC backend headers, defines helper macros, declares static helpers, and maps target hooks such as `TARGET_LEGITIMATE_ADDRESS_P`, `TARGET_OPTION_OVERRIDE`, `TARGET_FUNCTION_ARG`, and `TARGET_TRAMPOLINE_INIT` to CRIS implementations.
- The custom pass flow is:
  `make_pass_cris_postdbr_cmpelim` constructs `pass_cris_postdbr_cmpelim`, whose `gate` requires optimization plus delayed-branch and post-reload compare elimination flags, and whose `execute` runs `cris_postdbr_cmpelim`.
- `cris_postdbr_cmpelim` scans RTL linearly, tracks the previous CC-setting instruction, recognizes compares of a register against zero, tries to fold the comparison into an earlier defining instruction, and removes redundant compares when re-recognition succeeds.
- Address legitimacy flow starts in `cris_legitimate_address_p_hook`, delegates to `cris_legitimate_address_p`, and accepts base/autoincrement, constants, `PLUS` forms that encode BDAP/BIAP patterns, and some indirect memory forms. Reload repair for nested indexed addresses is handled separately by `cris_reload_address_legitimized`.
- Option processing flows through `cris_option_override`, which parses CRIS-specific numeric/string options such as `-march`, `-mcpu`, `-mtune`, and `-max-stackframe`, adjusts `target_flags`, rejects PIC, installs the machine-function allocator, and then calls `cris_option_override_after_change` to apply per-function-option-safe defaults such as disabling late combine unless explicitly set.
- Function entry/exit generation is centralized in `cris_expand_prologue` and `cris_expand_epilogue`. These routines compute aligned frame sizes, manage pretend/stdarg argument save areas, decide whether SRP and frame pointer need stack slots, save/restore general registers with either individual moves or `movem`, place outgoing arg space, and coordinate exception-handling stack adjustments before emitting the final return sequence.
- Calling convention flow uses `cris_setup_incoming_varargs` to spill unnamed register arguments into the pretend area, `cris_pass_by_reference` to move large aggregates to by-reference passing, `cris_function_arg[_1]` and `cris_function_incoming_arg` to assign r10-r13 for eligible arguments, and `cris_function_arg_advance` to track consumed register slots.
- Inline assembly adjustment goes through `cris_md_asm_adjust`, which always clobbers condition codes and usually clobbers MOF too unless constraints or operands explicitly touch MOF.

## Dependencies
- Heavy dependencies on GCC backend internals: `rtl.h`, `emit-rtl.h`, `recog.h`, `reload.h`, `optabs.h`, `cfgrtl.h`, `tree-pass.h`, `target-def.h`, and many others.
- Depends on CRIS macros, register numbers, and ABI constants from `cris.h` and generated machine description artifacts via `tm_p.h`, `insn-attr.h`, and `tm-constrs.h`.
- Uses generic GCC helpers such as `emit_insn`, `emit_move_insn`, `push_reload`, `gen_rtx_*`, `set_optab_libfunc`, `default_file_start`, `assemble_name`, and pass infrastructure types.

## Integration points
- Integrates with GCC's target hook system through `TARGET_*` macro overrides near the top of the file.
- Integrates with the RTL pass pipeline by exporting `make_pass_cris_postdbr_cmpelim`.
- Integrates with machine descriptions and reload/LRA through operand printing, address recognition, reload legalization, and cost hooks.
- Integrates with exception handling and unwinding through SRP save/restore decisions, `EH_RETURN_*`-related behavior, and frame-related RTL markings.
- Integrates with libgcc/runtime support by renaming arithmetic libfuncs (`__Mul`, `__Div`, `__Udiv`, `__Mod`, `__Umod`) and atomic compare-and-swap libfuncs for unaligned atomics.
- Integrates with frontend-visible ABI semantics through argument placement, struct return register selection, varargs save behavior, and frame-pointer requirements.

## Risks
- The file relies on many hand-maintained invariants around register numbering, frame layout, and movem contiguity. Small changes in register save policy or pseudo elimination can easily invalidate assumptions.
- `cris_postdbr_cmpelim` intentionally performs classic RTL scanning because reorg data flow is not considered reliable here; that makes the pass fragile around unusual instruction patterns, labels, or delay-slot interactions.
- `cris_option_override` rejects PIC outright. If toolchain expectations change, this failure path becomes an integration blocker rather than a soft incompatibility.
- Prologue/epilogue expansion mixes stack adjustment, frame notes, and EH behavior manually. Missing or incorrect `RTX_FRAME_RELATED_P` / `REG_INC` notes would risk bad unwind data or scheduler-induced miscompilations.
- `cris_md_asm_adjust` clobbers CC and usually MOF conservatively for compatibility. Inline asm users depending on narrower clobber behavior may see avoidable register pressure or constraint failures.
- Several comments document historical bugs or unsupported corner cases, especially around late combine, reload, and trampoline mechanics; these are maintenance hotspots.

## Test/build signals
- The file embeds multiple references to GCC tests that previously exposed bugs or regressions, including `gcc.target/cris/rld-legit1.c`, `gcc.target/cris/sync-3s.c`, `gcc.dg/ipa/iinline-attr.c`, and `g++.dg/eh/registers1.C`. Those references indicate known validation points.
- Compile-time gating is visible in the custom pass: it only runs when optimization, delayed branches, and compare elimination are enabled, so CRIS backend testing needs optimized builds to exercise it.
- Warning/error paths provide build-time signals: invalid `-max-stackframe` values trigger `internal_error`, unknown `-march/-mcpu/-mtune` strings trigger `error`, and oversized frames can trigger a `warning`.
- The backend assumes generated patterns such as `gen_add2_insn`, `cris_emit_movem_store`, `gen_cris_frame_deallocated_barrier`, and `gen_movsi` exist and remain compatible, so successful backend builds indirectly validate machine-description alignment with this file.
