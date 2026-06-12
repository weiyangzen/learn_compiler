# Research: sources/gcc/libffi/src/xtensa/ffitarget.h

## Purpose
This header defines Xtensa-specific libffi ABI types, calling-convention constants, and closure/trampoline feature macros. It is the compile-time contract shared by the Xtensa C and assembly backend files.

## Important APIs/data structures
- `ffi_arg` and `ffi_sarg`: native Xtensa unsigned/signed word carriers.
- `ffi_abi` enum with `FFI_SYSV` as the sole supported ABI and default.
- Register/stack layout constants: `FFI_REGISTER_NARGS`, `XTENSA_STACK_ALIGNMENT`, and `FFI_REGISTER_ARGS_SPACE`.
- Capability macros: `FFI_CLOSURES`, `FFI_NATIVE_RAW_API`, and `FFI_TRAMPOLINE_SIZE`.

## Control flow
No runtime logic exists. The preprocessor constants control stack sizing, register-argument save space, and feature availability.

## Dependencies
- Included via `ffi.h`.
- Consumed directly by `xtensa/ffi.c` and `xtensa/sysv.S`.

## Integration points
`FFI_REGISTER_ARGS_SPACE` and `FFI_TRAMPOLINE_SIZE` are especially important because both the C marshalling code and the assembly trampoline/save-area logic depend on them. `FFI_SYSV` is the ABI gate used by all Xtensa backend entry points.

## Risks
The constants here are structural. Changing them without updating `xtensa/ffi.c` and `xtensa/sysv.S` together would immediately break argument layout or closure trampoline copying.

## Test/build signals
The main signal is consistent behavior between the Xtensa C and assembly sources. Successful Xtensa builds and closure tests indirectly validate that the declared trampoline size and register-save constants are correct.
