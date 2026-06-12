# Research: sources/gcc/gcc/config/visium/visium.cc

## Purpose
`visium.cc` is the main GCC backend implementation file for the Visium target. It binds target hooks into `targetm`, implements ABI decisions such as argument passing and return conventions, handles register and frame management, emits target-specific assembly details, models scheduler costs and hazards for GR5/GR6 CPUs, initializes Visium runtime helper libfuncs, and installs a late RTL reorg pass (`mach2`) for backend cleanup.

## Important APIs/Data Structures
- `struct machine_libfuncs` and `visium_libfuncs`: per-target libfunc table for specialized `memcpy`, `memset`, and trampoline helpers.
- `struct machine_function`: per-function backend state with `frame_size`, `reg_parm_save_area_size`, `frame_needed`, and `flags_exposed`.
- `TARGET_GNU_ATTRIBUTES (visium_attribute_table, ...)`: declares the `interrupt` function attribute.
- `struct gcc_target targetm = TARGET_INITIALIZER;`: installs most Visium target hooks, including calling convention, addressing, printing, reload, scheduling, cost, trampoline, and hard-register predicates.
- `pass_visium_reorg` / `make_pass_visium_reorg`: defines a machine-dependent RTL pass that calls `visium_reorg ()`.
- Key helper entry points visible in this file include `visium_option_override`, `visium_init_libfuncs`, `visium_conditional_register_usage`, `visium_md_asm_adjust`, `visium_data_alignment`, `visium_hard_regno_rename_ok`, `prepare_move_operands`, hazard checks like `gr5_hazard_bypass_p`, and frame/prologue support routines further down the file.

## Control Flow
- GCC startup for the target reaches this file through `targetm` hook registration. The file configures hook dispatch up front, then GCC calls individual Visium functions during expansion, reload, scheduling, assembly output, and final RTL rewriting.
- `visium_option_override` runs during option processing. It warns on unsupported PIC, applies default architecture flags, derives tuning/alignment policy from `-mcpu`, and adjusts inlining growth parameters.
- `visium_init_libfuncs` registers helper routines that later expansion can emit instead of inline block operations or trampoline parity logic.
- During function compilation, per-function state is created through `visium_init_machine_status`, then calling convention hooks such as `visium_function_arg`, `visium_function_arg_advance`, `visium_setup_incoming_varargs`, and value-return hooks are consulted as the middle end lowers calls.
- Register availability is finalized in `visium_conditional_register_usage`, which masks supervisor-only or FPU registers depending on target flags and may switch the reserved long-branch register.
- Scheduler hooks `visium_issue_rate`, `visium_adjust_priority`, and `visium_adjust_cost` are used during instruction scheduling to reflect GR5/GR6 differences, especially FP latency and return prediction behavior.
- Operand legality and printing flow through `visium_legitimate_constant_p`, `visium_legitimate_address_p`, `visium_legitimize_address`, `visium_print_operand`, and `visium_print_operand_address`.
- Inline asm handling passes through `visium_md_asm_adjust`, which forcibly clobbers the flags register to preserve compatibility with the older cc0-style model.
- The `mach2` pass runs late and delegates to `visium_reorg ()`, which is where backend-specific RTL reorganization and hazard cleanup happen after generic passes have finished.

## Dependencies
- GCC backend infrastructure: `backend.h`, `target.h`, `rtl.h`, `tree.h`, `emit-rtl.h`, `recog.h`, `reload.h`, `tree-pass.h`, `target-def.h`, and many other middle-end/backend headers.
- Target-generated or target-specific interfaces from `tm_p.h`, `tm-constrs.h`, and `insn-attr.h`, especially scheduler attributes such as `enum attr_type`.
- GCC GC support via `GTY(())` annotations on target state.
- Global option and optimization state such as `flag_pic`, `target_flags`, `reload_completed`, and `global_options`.
- Libfunc initialization through `init_one_libfunc`.

## Integration Points
- Integrates with GCC’s hook-based target interface through dozens of `TARGET_*` assignments.
- Cooperates with the Visium machine description and generated attribute tables through `insn-attr.h` and routines like `get_attr_type`.
- Uses function-level attributes: `interrupt` affects legality of supervisor mode, sibling calls, and hard-register renaming.
- Connects to assembler emission via operand printers and target asm adjustment.
- Connects to late optimization through the `pass_visium_reorg` RTL pass.
- Works with target macros and declarations in `visium.h`; that header defines the architectural constants, register layout, and many macros that this implementation relies on.

## Risks
- The file is large and highly stateful; subtle interactions among `target_flags`, reload state, and per-function booleans like `flags_exposed` can produce backend-only regressions.
- `visium_adjust_cost` contains architecture-specific scheduling exceptions; incorrect attribute classification or pattern shape assumptions can silently degrade codegen quality or correctness.
- Register masking in `visium_conditional_register_usage` changes hard-register availability dynamically. Any mismatch with prologue/epilogue logic or machine descriptions can cause allocation failures or invalid code.
- The inline-asm flags clobber policy is intentionally conservative; changes here can break compatibility with existing asm code.
- Frame and branch-register logic depend on whether LR is saved and whether supervisor mode is enabled, so edge cases around leaf functions and interrupt handlers are sensitive.

## Test/Build Signals
- Build-time signal: this file must compile against GCC backend headers and generated target artifacts such as `insn-attr.h`; failures there usually indicate hook signature drift or machine-description mismatches.
- Runtime/codegen signals: scheduler behavior differs between `PROCESSOR_GR5` and `PROCESSOR_GR6`, so backend tests should cover both CPU settings.
- ABI signals: varargs, trampoline initialization, interrupt handlers, and sibling-call eligibility are all areas that need target-specific execution or assembly comparison tests.
- Assembly-output signals: operand printing, register usage masking, and delay-slot/hazard handling are best validated by `-S` tests that match emitted assembly patterns.
