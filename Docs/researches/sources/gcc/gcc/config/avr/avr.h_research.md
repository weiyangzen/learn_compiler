# Research: sources/gcc/gcc/config/avr/avr.h

## Purpose
`avr.h` is the central target description header for GCC's AVR backend. It defines the machine model that the generic compiler uses for AVR: register files, ABI properties, stack layout, section behavior, assembler hooks, driver spec integration, and per-function backend state. This file is the contract layer between generic GCC infrastructure and AVR-specific implementation code.

## Important APIs/Data Structures
- `avr_addrspace_t` and `avr_addrspace[]`: describe AVR named address spaces, including memory class, pointer width, segment number, and section prefix.
- `enum reg_class`: defines AVR register classes such as pointer classes, load-capable classes, and `CC_REG`.
- `CUMULATIVE_ARGS`: tracks argument passing state with remaining register count, next register number, and whether stack arguments appear.
- `struct machine_function`: stores AVR per-function state such as interrupt/signal classification, naked/OS-task flags, `gasisr` bookkeeping, stack usage, sibcall restrictions, and pass-tracking state.
- Driver-facing entry points declared near the end: `avr_devicespecs_file`, `avr_double_lib`, and `avr_no_devlib`.
- Macro hooks such as `TARGET_CPU_CPP_BUILTINS`, `INIT_CUMULATIVE_ARGS`, `RETURN_ADDR_RTX`, `ADJUST_INSN_LENGTH`, `INIT_EXPANDERS`, and `ACCUMULATE_OUTGOING_ARGS`.

## Control Flow
- During compiler startup, generic GCC includes this header through `tm.h` and binds many target hooks and constants from macro definitions.
- During argument lowering, `INIT_CUMULATIVE_ARGS` and `FUNCTION_ARG_REGNO_P` route ABI decisions into AVR-specific helper functions.
- During frame elimination and unwind setup, stack macros and `INITIAL_ELIMINATION_OFFSET`, `INCOMING_RETURN_ADDR_RTX`, and CFA-related macros steer generic prologue/epilogue logic.
- During assembly emission, macros such as `ASM_DECLARE_FUNCTION_NAME`, `ASM_OUTPUT_ADDR_VEC`, register push/pop printers, section ops, and constructor/destructor hooks direct emitted text.
- During driver expansion, `EXTRA_SPEC_FUNCTIONS` and `DRIVER_SELF_SPECS` register and invoke the AVR driver helper functions defined in `driver-avr.cc`.

## Dependencies
- Depends on many AVR helper functions implemented elsewhere, inferred from macro references: register classification, elimination offsets, return address materialization, constructor output, ISR handling, address vectors, and instruction length adjustment.
- Couples directly to `specs.h` behavior through `DRIVER_SELF_SPECS` and to generated device specs through `%:device-specs-file(...)`.
- Uses GCC generic facilities such as hard-register sets, DWARF CFA machinery, target pragmas, and per-function `cfun->machine` storage.

## Integration Points
- Integrates with [`driver-avr.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/driver-avr.cc) through `EXTRA_SPEC_FUNCTIONS`.
- Integrates with [`specs.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/specs.h) and generated `device-specs` files through `DRIVER_SELF_SPECS`.
- Exposes policy consumed by [`elf.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/elf.h), especially function-name declaration indirection.
- The `machine_function` fields suggest coordination with AVR passes and ISR pseudo-instruction handling outside this header.

## Risks
- This file is macro-dense; small changes can silently alter ABI, register allocation, unwind info, or driver behavior across the entire backend.
- Several decisions are architecture-conditional (`AVR_TINY`, `AVR_XMEGA`, 8-bit vs 16-bit SP, 2-byte vs 3-byte PC), so incorrect feature detection can miscompile code or break multilib selection.
- `DRIVER_SELF_SPECS` and spec-function declarations couple the backend tightly to driver-side option rewriting; mismatches there can cause wrong libraries or wrong device specs.
- The per-function ISR/state flags are subtle and indicate many corner cases around interrupt attributes and pseudo-instruction usage.

## Test/Build Signals
- Build signal: this header is not standalone; it is consumed by GCC target configuration via `tm.h`.
- Build signal: the declared driver spec functions must link against the implementations in `driver-avr.cc`.
- Build signal: the macros referencing AVR helpers require corresponding implementations to exist and match signatures.
- Good regression targets would be AVR ABI tests, interrupt-function codegen tests, multilib/device-spec selection tests, and DWARF CFA/unwind tests because those are the high-impact surfaces this header controls.
