# Research: sources/gcc/libffi/src/moxie/ffitarget.h

## Purpose
This header defines the Moxie-specific `libffi` ABI surface: argument word types, the only supported ABI enum, and closure/trampoline feature macros.

## Important APIs/Data Structures
- `typedef unsigned long ffi_arg;`
- `typedef signed long ffi_sarg;`
- `enum ffi_abi { FFI_EABI, FFI_DEFAULT_ABI = FFI_EABI }`
- `FFI_CLOSURES`, `FFI_NATIVE_RAW_API`, `FFI_TRAMPOLINE_SIZE`

## Control Flow
There is no runtime logic here. Its role is compile-time selection: C code and assembly use the ABI enum to reject unsupported call interfaces, and closure code sizes trampolines using `FFI_TRAMPOLINE_SIZE`.

## Dependencies
- Included through `ffi.h`.
- Consumed by Moxie `ffi.c` and any assembly trampoline implementation.

## Integration Points
- `ffi_prep_cif_machdep` in `moxie/ffi.c` expects `FFI_EABI`.
- `ffi_prep_closure_loc` relies on the declared 12-byte trampoline size.
- Core `libffi` build logic uses these macros to advertise closure support and disable the native raw API.

## Risks
- The ABI list is intentionally minimal; adding another ABI requires updates across callers, headers, and assembly.
- If `FFI_TRAMPOLINE_SIZE` drifts from the emitted instruction sequence, closure memory allocation and code generation break.

## Test/Build Signals
- A correct build should expose only `FFI_EABI` for Moxie.
- Closure-enabled builds depend on `FFI_CLOSURES == 1`.
- This file is small but high impact: mismatched macro values usually fail as runtime ABI bugs rather than compile errors.
