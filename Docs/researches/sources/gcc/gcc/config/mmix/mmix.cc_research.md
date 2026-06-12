# Research: sources/gcc/gcc/config/mmix/mmix.cc

## Purpose

`mmix.cc` is the MMIX target implementation file that binds the architectural policy from `mmix.h` to GCC's target hook surface. It covers option override behavior, calling convention decisions, stack frame expansion, varargs handling, exception-return support, operand/address printing, object emission helpers, and a late reorg pass that adapts MMIX's register-stack ABI at assembly output time.

## Important APIs and Data Structures

`struct machine_function` is the key per-function state. It tracks whether a function has a landing pad, the highest saved stack-register number, and whether assembly emission is currently in the prologue. That state feeds frame layout, EH handling, and output-time register renumbering.

The file exports or implements several target-specific helpers consumed by macros in `mmix.h` and patterns in `mmix.md`:

- `mmix_init_expanders`, `mmix_option_override`: initialize per-function state and disable unsupported features such as `-fpic`.
- `mmix_function_arg`, `mmix_function_incoming_arg`, `mmix_function_arg_advance`, `mmix_pass_by_reference`: implement the MMIX calling convention.
- `mmix_function_value`, `mmix_libcall_value`, `mmix_function_value_regno_p`, `mmix_struct_value_rtx`: define return-value placement, including multi-register MMIXware ABI returns.
- `mmix_expand_prologue`, `mmix_expand_epilogue`, `mmix_initial_elimination_offset`, `mmix_return_addr_rtx`: define frame layout and unwind-visible save/restore behavior.
- `mmix_legitimate_address_p`, `mmix_constant_address_p`, `mmix_legitimate_constant_p`: encode MMIX addressability rules, including the `GETA` alignment restrictions and the optional `TARGET_BASE_ADDRESSES` relaxation.
- `mmix_print_operand`, `mmix_print_operand_address`, `mmix_output_register_setting`, `mmix_output_condition`: map RTL to MMIX/MMIXAL-flavored assembly syntax.
- `mmix_assemble_integer`, `mmix_asm_output_ascii`, section/label emitters, trampoline helpers, and thunk emitters: cover assembler-facing integration.

The file finishes by wiring these workers into `targetm` through a large set of `TARGET_*` hook definitions.

## Control Flow

Most control flow in this file is hook-driven rather than pass-driven:

1. GCC initializes the target and calls `mmix_option_override`, which rejects PIC, restores generic assembler pseudos in debug-oriented output modes, and leaves `targetm` configured for MMIX's custom integer emitters.
2. `mmix_init_expanders` installs `mmix_init_machine_status`, so each function starts with cleared MMIX-specific state.
3. During argument lowering, GCC drives `mmix_function_arg_1`, `mmix_function_arg_advance`, and `mmix_pass_by_reference` to decide whether values live in the 16 argument registers or spill to memory.
4. During prologue/epilogue expansion, `mmix_expand_prologue` computes total stack allocation, chunks large stack moves through `mmix_emit_sp_add`, saves frame pointer, EH metadata, register-stack metadata, and global registers, while `mmix_expand_epilogue` reverses those actions and optionally applies EH stack adjustment.
5. Late in RTL, `mmix_reorg` does not rewrite instructions directly; instead it computes `highest_saved_stack_register`, which later changes how output register numbers are printed under the default ABI.
6. During final assembly emission, operand printers, integer emitters, and label/section helpers convert GCC RTL and symbols into the mixed MMIXAL/ELF syntax this backend expects.

Special-case paths are prominent. EH support adds return-address and register-stack saves, varargs pre-spill incoming argument registers, and large constants or stack deltas are synthesized through multi-instruction sequences rather than simple immediates.

## Dependencies

The file depends heavily on GCC backend RTL infrastructure:

- core target/hook plumbing: `target.h`, `target-def.h`, `backend.h`, `tm_p.h`
- RTL construction and validation: `rtl.h`, `emit-rtl.h`, `recog.h`, `optabs.h`, `expr.h`, `explow.h`
- register and frame analysis: `regs.h`, `df.h`, `calls.h`
- assembly/data emission: `output.h`, `varasm.h`, `stor-layout.h`, `dwarf2.h`
- front-end visible type information for calling convention choices: `tree.h`, `builtins.h`

It also depends directly on policy macros and declarations from `mmix.h`, especially register numbers, ABI constants, frame macros, and address legality rules.

## Integration Points

`mmix.cc` is the executable half of the MMIX port. It integrates with:

- `mmix.h`, which exposes most of its helpers through macros and target definitions.
- `mmix.md`, which relies on exported helpers such as `mmix_expand_prologue`, `mmix_gen_compare_reg`, operand printers, and EH helpers.
- GCC's DWARF/unwind machinery, via frame-related notes, return-address decisions, and `mmix_debugger_regno`.
- GCC's libcall selection, via `mmix_init_libfuncs`, which remaps `ffs` expansion to `__ffsdi2`.
- assembler/linker behavior, via custom section syntax, integer emitters, thunk output, and the MMIXAL compatibility layer.

## Risks

- PIC is explicitly unsupported. The file warns and disables `-fpic`/`-fPIC`, so any caller assuming working PIC generation will silently get non-PIC code.
- EH handling is partly a workaround for the MMIX register stack. Comments repeatedly note that DWARF cannot fully describe the register-stack state, so landing-pad and return-address saves are compensating mechanisms with acknowledged limitations.
- The default ABI depends on output-time register renumbering rather than earlier RTL normalization. Bugs in `mmix_reorg` or `MMIX_OUTPUT_REGNO` would surface late and could be hard to diagnose.
- Address legality is stricter than generic constant folding suggests, especially around `GETA`-compatible constants and non-word-aligned symbolic addends.
- Several paths contain `internal_error`, `fatal_insn`, or `sorry` guards for unimplemented or unexpected modes, especially multi-register returns and operand formatting.

## Test/Build Signals

- The file publishes a full `targetm` implementation, so build success requires that generated MMIX machine descriptions, constraints, and macros stay consistent with these hook signatures.
- `mmix_option_override` emits warnings for unsupported PIC, which is a clear behavioral signal in compiler tests.
- Prologue/epilogue code marks frame-related insns and manipulates unwind notes, so exception-handling and DWARF tests are high-value signals.
- Assembly-output compatibility depends on debug-related flags: the backend intentionally switches away from MMIXAL-specific integer directives under verbose/debug asm modes.
- `mmix_use_simple_return`, `mmix_expand_prologue`, and `mmix_expand_epilogue` are sensitive to `reload_completed`, `df_regs_ever_live_p`, and frame-pointer decisions, so optimization-level and leaf/non-leaf coverage matter for backend validation.
