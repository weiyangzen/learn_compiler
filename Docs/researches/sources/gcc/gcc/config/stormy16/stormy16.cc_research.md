# Research: sources/gcc/gcc/config/stormy16/stormy16.cc

## Purpose
This is the main Xstormy16 backend implementation file. It provides the target hook implementations that turn the macro contracts in `stormy16.h` and declarations in `stormy16-protos.h` into actual RTL expansion, ABI handling, section selection, builtin support, varargs lowering, operand printing, machine-dependent reorganization, and attribute handling.

## Important APIs/Data Structures
- `struct xstormy16_stack_layout` models frame construction with `locals_size`, `register_save_size`, `stdarg_save_size`, `frame_size`, `first_local_minus_ap`, `sp_minus_fp`, and `fp_minus_ap`.
- Prologue/epilogue logic is implemented by `xstormy16_compute_stack_layout`, `xstormy16_expand_prologue`, `xstormy16_expand_epilogue`, `xstormy16_initial_elimination_offset`, `xstormy16_can_eliminate`, `direct_return`, and `xstormy16_epilogue_uses`.
- Calling-convention hooks include `xstormy16_function_arg`, `xstormy16_function_arg_advance`, `xstormy16_function_value`, `xstormy16_libcall_value`, `xstormy16_function_value_regno_p`, and the `va_list`/`va_start`/`va_arg` handlers.
- Addressing and reload helpers include `xstormy16_legitimate_address_p`, `xstormy16_mode_dependent_address_p`, `xstormy16_secondary_reload_class`, `xstormy16_preferred_reload_class`, and below-100 symbol classification.
- Instruction expansion helpers cover branches, moves, shifts, calls, case tables, arithmetic, and peephole-style transformations such as `xstormy16_emit_cbranch`, `xstormy16_split_cbranch`, `xstormy16_expand_move`, `xstormy16_expand_arith`, `xstormy16_output_shift`, `xstormy16_expand_iorqi3`, and `xstormy16_expand_andqi3`.
- Section and symbol integration is handled by `bss100_section`, `xstormy16_asm_init_sections`, `xstormy16_asm_output_aligned_common`, `xstormy16_encode_section_info`, constructor/destructor emitters, and thunk output.
- Builtins and attributes are wired through `xstormy16_init_builtins`, `xstormy16_expand_builtin`, `xstormy16_handle_interrupt_attribute`, `xstormy16_handle_below100_attribute`, and the final `struct gcc_target targetm = TARGET_INITIALIZER;`.

## Control Flow
The file’s central control path is frame construction. `xstormy16_compute_stack_layout` inspects local size, live registers, interrupt-function status, and `stdarg` state to derive a consistent frame model. That model is consumed by elimination-offset logic, `direct_return`, and both prologue and epilogue expansion. Prologue emission pushes register arguments for varargs first, then callee-saved or interrupt-required registers, then allocates locals and establishes the hard frame pointer when necessary. Epilogue emission reverses those steps and chooses either normal or interrupt return instructions.

The second major path is call ABI handling. `xstormy16_function_arg_advance` and `xstormy16_function_arg` enforce the “all in registers or all on stack” rule for partially fitting arguments. The varargs implementation builds a backend-specific `va_list` record containing a base pointer and byte count, initializes it in `va_start`, and computes addresses in `va_arg` using register-area and stack-area thresholds.

Instruction-level expansion forms the third path. Branches are split or emitted differently depending on mode and comparison type. Move expansion decides whether a direct form is legal, then falls back to split sequences. Shift, arithmetic, case dispatch, and call expansion all generate RTL sequences tailored to the target’s small register file and addressing restrictions.

Finally, target wiring happens at file scope by redefining many `TARGET_*` hooks. That map is the integration spine connecting generic GCC passes to this file’s concrete implementations.

## Dependencies
- Includes GCC core headers such as `config.h`, `system.h`, `coretypes.h`, `tm.h`, and frontend/backend support headers.
- Depends on declarations from `stormy16-protos.h` and contracts from `stormy16.h`.
- Uses global GCC state including `cfun`, `crtl`, `reload_completed`, `frame_pointer_needed`, `df_regs_ever_live_p`, `call_used_or_fixed_reg_p`, and generic section/output helpers.
- Attribute and builtin support rely on tree APIs, pragma parsing, and RTL builders from GCC core.

## Integration Points
- Implements most of the Xstormy16 `TARGET_*` hooks, including cost modeling, printing, varargs, reload preference, address legitimacy, trampolines, builtins, reorg, and function return conventions.
- Cooperates with `stormy16.h` register and stack macros; many algorithms assume those constants are exact.
- The `below100` attribute and `bss100_section` form a dedicated integration path for special addressing modes and symbol placement.
- C++ support is present through thunk emission, and language/runtime integration is visible in constructor/destructor section emission.

## Risks
- Frame logic is tightly coupled to interrupt handling, varargs, and elimination math; small mistakes can corrupt unwind info, saved registers, or argument access.
- The target has nonstandard memory/register constraints, especially the “first eight registers can touch memory” rule, so reload and move expansion are sensitive to edge cases.
- `xstormy16_function_profiler` is a `sorry` stub, which means profiling support is intentionally incomplete and remains a user-visible limitation.
- Section and attribute behavior for `below100` symbols is special-cased; regressions there would likely surface only for a narrow class of objects.
- Many hooks are cross-dependent. For example, address legitimacy, operand printing, and reorg assumptions must all agree on valid forms.

## Test/Build Signals
- ABI tests should cover normal and interrupt functions, leaf and non-leaf frames, varargs, nested functions, and aggregate returns.
- Code-generation tests should inspect branch lowering, move splitting, special `below100` addressing, switch tables, and shift/arithmetic patterns.
- Assembler-output tests should check constructor/destructor sections, thunk output, `.bss_below100` placement, and operand syntax.
- Build-time target-hook registration is also a signal: failures there would prevent the backend from linking into GCC at all.
