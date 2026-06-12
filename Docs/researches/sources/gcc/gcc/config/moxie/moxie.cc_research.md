# Research: sources/gcc/gcc/config/moxie/moxie.cc

## Purpose

`moxie.cc` implements the Moxie target backend in a compact, mostly hook-driven style. It defines return-value placement, operand/address printing, per-function frame accounting, prologue/epilogue expansion, varargs setup, simple calling-convention rules, nested-function trampolines, and basic address legality for the architecture.

## Important APIs and Data Structures

The core per-function state is:

- `struct machine_function`

with fields for:

- `callee_saved_reg_size`
- `local_vars_size`
- `size_for_adjusting_sp`

Key workers include:

- ABI/return helpers: `moxie_return_in_memory`, `moxie_function_value`, `moxie_libcall_value`, `moxie_function_value_regno_p`
- assembly printers: `moxie_print_operand`, `moxie_print_operand_address`, plus the diagnostic helper `moxie_operand_lossage`
- frame management: `moxie_compute_frame`, `moxie_expand_prologue`, `moxie_expand_epilogue`, `moxie_initial_elimination_offset`
- varargs and calling convention: `moxie_setup_incoming_varargs`, `moxie_function_arg`, `moxie_function_arg_advance`, `moxie_pass_by_reference`, `moxie_arg_partial_bytes`
- nested functions and trampolines: `moxie_static_chain`, `moxie_asm_trampoline_template`, `moxie_trampoline_init`
- address legality: `moxie_offset_address_p`, `moxie_legitimate_address_p`, `moxie_reg_ok_for_base_p`

The file ends by mapping these helpers into `targetm`.

## Control Flow

The target's control flow is straightforward:

1. `moxie_option_override` installs `moxie_init_machine_status` and optionally enables `MASK_HAS_MULX` for Moxiebox builds.
2. Each function uses `moxie_compute_frame` to derive local-variable size, callee-saved save area, and the total stack adjustment.
3. `moxie_expand_prologue` saves callee-saved registers with `movsi_push` patterns and subtracts the remaining frame size from the stack pointer, chunking large constants through register `r12` when needed.
4. `moxie_expand_epilogue` reconstructs an address to the save area, restores saved registers in reverse order with `movsi_pop`, and emits the return jump.
5. During argument lowering, the backend assigns up to eight argument registers, uses pass-by-reference for aggregates or large values, and spills remaining varargs registers into the pretend-argument area.
6. Final assembly emission uses narrow operand/address printers that accept only the small set of RTL forms the target expects.

Compared with MMIX or MN10300, there is little late optimization logic; most behavior happens directly in target hooks during expansion and final emission.

## Dependencies

`moxie.cc` depends on:

- GCC target plumbing: `target.h`, `target-def.h`, `backend.h`
- RTL and expansion support: `rtl.h`, `emit-rtl.h`, `expr.h`, `calls.h`
- register and dataflow state: `regs.h`, `df.h`
- assembler/data emission: `output.h`, `varasm.h`, `stor-layout.h`
- type information: `tree.h`, `builtins.h`

It also depends on Moxie register constants and patterns supplied elsewhere in the target port.

## Integration Points

- `moxie-protos.h` exposes the frame-related entry points from this file.
- The machine description uses the exported prologue/epilogue and elimination helpers.
- GCC generic call lowering enters through the `TARGET_FUNCTION_ARG`, `TARGET_SETUP_INCOMING_VARARGS`, and value-return hooks defined here.
- Nested-function support is integrated through the static-chain and trampoline hooks.

## Risks

- Address and operand printers are intentionally strict and call `abort`, `internal_error`, or operand-lossage paths on unexpected RTL shapes. That keeps the backend simple but fragile against RTL-shape drift.
- Prologue stack-adjustment chunking contains special handling around immediate-size boundaries; mistakes there would show up only in larger frames.
- The backend always requires a frame pointer via `TARGET_FRAME_POINTER_REQUIRED hook_bool_void_true`, which simplifies elimination but may hide optimization opportunities and increases dependence on frame-shape correctness.
- Varargs setup assumes the target's register window and argument-area layout exactly match the hard-coded slot formulas.

## Test/Build Signals

- Build success requires that machine-description patterns such as `gen_movsi_push`, `gen_movsi_pop`, and `gen_returner` remain available with the expected signatures.
- ABI tests should cover small returns in `r0`, large returns in memory, aggregate pass-by-reference, and partial-register argument cases.
- Prologue/epilogue tests with small and large frames are important because the code has multiple immediate-size paths.
- Nested-function and trampoline tests are relevant because this file emits the executable trampoline template directly.
