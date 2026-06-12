# Research: sources/gcc/gcc/config/epiphany/epiphany.h

## Purpose
Defines the Epiphany target ABI, register file, stack model, argument passing, addressing constraints, assembler syntax, mode-switch entities, and assorted target macros that steer GCC's generic backend.

## Important APIs/Data Structures
- Preprocessor/driver macros: `TARGET_CPU_CPP_BUILTINS`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `EXTRA_SPECS`.
- ABI/layout macros: endianness, `UNITS_PER_WORD`, alignment rules, `ROUND_TYPE_ALIGN`, `ADJUST_FIELD_ALIGN`, scalar type sizes.
- Register model: `FIRST_PSEUDO_REGISTER`, register-number constants, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`, `enum reg_class`, `REG_CLASS_CONTENTS`.
- Per-function state type `machine_function_t`.
- Stack/argument macros: `STACK_POINTER_OFFSET`, `FIRST_PARM_OFFSET`, `ELIMINABLE_REGS`, `CUMULATIVE_ARGS`, `PASS_IN_REG_P`.
- Mode-switch definitions: `NUM_MODES_FOR_MODE_SWITCHING`, `TARGET_INSERT_MODE_SWITCH_USE`, Epiphany mode-switch entity enum.

## Control Flow
This file is macro-driven configuration, not executable logic. GCC uses it to:
1. Define frontend-visible builtins and driver specs.
2. Build target data-layout and register-allocation behavior.
3. Route generic passes toward Epiphany-specific helper functions in `epiphany.cc`.
4. Parameterize mode-switch optimization and assembly printing.

## Dependencies
- Expects support code in `epiphany.cc` for nearly every nontrivial hook.
- Uses GCC-wide macros/types such as `machine_mode`, `HARD_REG_SET`, and section/output helpers.
- Relies on generated mode and attribute enums matching the declared mode-switch entities and CC modes.

## Integration Points
- Included by the target backend and generated machine-description code.
- Serves as the contract tying driver specs, ABI rules, register classes, and mode-switch passes together.
- Influences debugger/unwind behavior, though DWARF unwind support is explicitly limited (`DWARF2_UNWIND_INFO 0`).

## Risks
- This is the backend's ABI backbone; small macro changes can alter calling convention, layout, register allocation, or emitted assembly.
- Some comments document deliberate workarounds for vector alignment and imperfect unwind support.
- Conditional behavior for interrupt returns, PIC, half register files, and FP normal modes makes configuration-space testing important.

## Test/Build Signals
- Good signals include target macro sanity during bootstrap, assembly diffs for prologues/calls, and ABI-sensitive tests for structs, varargs, vectors, and interrupt handlers.
- Driver spec and builtin checks are also relevant because this header owns startup files and target predefines.
