# Research: sources/gcc/libffi/src/m32r/ffitarget.h

## Purpose
Defines M32R-specific libffi ABI types and feature flags.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: native word-sized argument types.
- `enum ffi_abi`: exposes `FFI_SYSV` as the only supported ABI.
- `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE`, `FFI_NATIVE_RAW_API`: compile-time feature macros.

## Control flow
No runtime logic is present. The critical signal is `FFI_CLOSURES 0`, which tells the rest of libffi that the M32R port does not implement closure entry points.

## Dependencies
Must be included via `ffi.h`.

## Integration points
Consumed by `sources/gcc/libffi/src/m32r/ffi.c` and `sysv.S` through the public libffi headers.

## Risks
The nonzero trampoline-size macro is effectively dead data because closures are disabled; that can confuse maintainers. Any accidental enablement of closures without backend work would expose missing symbols or undefined behavior.

## Test/build signals
Build-time behavior is simple and mostly shaped by the inclusion guard. The main validation point is that closure-dependent code should not be compiled for this target.
