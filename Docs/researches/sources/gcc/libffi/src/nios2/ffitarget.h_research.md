# Research: sources/gcc/libffi/src/nios2/ffitarget.h

## Purpose
This header defines the Nios II target contract for `libffi`, including ABI enumeration, aggregate alignment rules, and closure/trampoline capabilities.

## Important APIs/Data Structures
- `ffi_arg` / `ffi_sarg`
- `enum ffi_abi { FFI_SYSV, FFI_DEFAULT_ABI = FFI_SYSV }`
- `FFI_AGGREGATE_ALIGNMENT 4`
- `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE 28`, `FFI_NATIVE_RAW_API`

## Control Flow
This file is compile-time configuration only. It tells the generic `libffi` machinery which ABI values are valid and forces structure alignment to 4 bytes, matching the documented Nios II ABI and the packing logic in `ffi.c`.

## Dependencies
- Must be included through `ffi.h`; the header explicitly rejects direct inclusion.
- Used by `nios2/ffi.c` and assembly trampolines.

## Integration Points
- `FFI_AGGREGATE_ALIGNMENT` feeds generic type layout decisions before `ffi_prep_args` or closure helpers run.
- `FFI_TRAMPOLINE_SIZE` must match the 7-instruction trampoline emitted in `ffi_prep_closure_loc`.

## Risks
- The structure alignment override is easy to overlook but critical for ABI correctness.
- Any future ABI addition would require extending the enum and matching runtime dispatch code.

## Test/Build Signals
- Compile-time include guard behavior helps catch incorrect direct inclusion.
- Closure support is enabled and sized for the current trampoline encoding.
- The jump from macro definitions here to machine-code layout in `ffi.c` means regressions are most likely caught by architecture-specific closure tests.
