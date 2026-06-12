# Research: sources/gcc/libffi/src/pa/ffitarget.h

## Purpose
This header defines the PA-RISC target configuration for `libffi`, including ABI selection by platform, closure support, stack-sizing behavior, and PA-specific pseudo-types for small struct returns.

## Important APIs/Data Structures
- `ffi_arg` / `ffi_sarg`
- `enum ffi_abi` with `FFI_PA32` or `FFI_PA64` depending on `PA_LINUX`, `PA_HPUX`, or `PA64_HPUX`
- `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION`
- `FFI_TRAMPOLINE_SIZE` (`12` for PA32, `32` for PA64)
- `FFI_TYPE_SMALL_STRUCT1` through `FFI_TYPE_SMALL_STRUCT8`
- `FFI_PA_TYPE_LAST` compile-time consistency check against `FFI_TYPE_LAST`

## Control Flow
This file contributes compile-time control only. It tells the generic layer that PA computes its own stack sizes, exposes the ABI enum that `ffi_prep_cif_machdep` validates, and defines the negative flag values consumed by PA assembly jump tables and closure code.

## Dependencies
- Included through `ffi.h`.
- Consumed by `pa/ffi.c`, `pa/ffi64.c`, and PA assembly files.

## Integration Points
- The small-struct constants are interpreted directly by `ffi_call_pa32` jump tables and by closure result-rewrite logic.
- `FFI_TRAMPOLINE_SIZE` must match the function-descriptor/trampoline layouts emitted in the C sources.

## Risks
- The `FFI_TYPE_LAST` consistency check signals that adding new generic `ffi_type` values can silently invalidate PA assembly jump tables.
- ABI enum members are mutually exclusive by preprocessor path; build configuration errors can produce the wrong target contract.

## Test/Build Signals
- The preprocessor `#error "You likely have broken jump tables"` is an explicit maintenance tripwire.
- Closure and custom stack sizing are both enabled, so PA builds depend on this header for multiple subsystems at once.
