# Research: sources/gcc/gcc/config/riscv/rtems.h

## Purpose
This subtarget header customizes the RISC-V GCC target for RTEMS ELF systems by overriding the OS-specific predefined macros emitted during preprocessing.

## Important APIs/Data Structures
- Redefines `TARGET_OS_CPP_BUILTINS`.
- Emits `__rtems__` and `__USE_INIT_FINI__` through `builtin_define`.
- Emits `system=rtems` through `builtin_assert`.
- No structs, enums, or runtime data structures are defined.

## Control Flow
- The only control flow is the macro-expanded `do { ... } while (0)` body of `TARGET_OS_CPP_BUILTINS()`.
- When GCC initializes target preprocessor builtins for this subtarget, that hook runs and injects RTEMS-specific preprocessor state.

## Dependencies
- Relies on GCC's standard target hook mechanism for OS CPP builtins.
- Assumes the surrounding RISC-V configuration selects this header for RTEMS targets.

## Integration Points
- Affects frontend preprocessing and conditional compilation in user code and runtime headers.
- Interacts with startup/runtime expectations through `__USE_INIT_FINI__`, which influences init/fini handling.

## Risks
- The file is small but ABI-adjacent: wrong predefined macros can break RTEMS system headers or target-specific conditional code.
- Because this is a subtarget override, accidental divergence from other RTEMS ports can create subtle platform inconsistencies.

## Test/Build Signals
- Preprocessor tests that inspect predefined macros for `riscv*-rtems*` configurations are the key signal.
- Breakage also shows up quickly when compiling RTEMS headers or runtime startup code that expects these definitions.
