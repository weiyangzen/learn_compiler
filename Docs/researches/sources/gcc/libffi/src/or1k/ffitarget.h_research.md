# Research: sources/gcc/libffi/src/or1k/ffitarget.h

## Purpose
This header exposes the OpenRISC-specific compile-time ABI contract for `libffi`, including variadic-call support metadata that the OR1K runtime code depends on.

## Important APIs/Data Structures
- `ffi_arg` / `ffi_sarg`
- `enum ffi_abi { FFI_SYSV, FFI_DEFAULT_ABI = FFI_SYSV }`
- `FFI_CLOSURES`, `FFI_NATIVE_RAW_API`, `FFI_TRAMPOLINE_SIZE 24`
- `FFI_TARGET_SPECIFIC_VARIADIC 1`
- `FFI_EXTRA_CIF_FIELDS unsigned nfixedargs;`

## Control Flow
This file contributes no runtime behavior directly, but it changes the shape of `ffi_cif` by adding `nfixedargs`. That field is used by `or1k/ffi.c` to decide where variadic arguments stop using the register window and start living only on the stack.

## Dependencies
- Must be pulled in through `ffi.h`.
- Consumed by `or1k/ffi.c` and any generic `libffi` code that prepares variadic CIFs.

## Integration Points
- `ffi_prep_cif_machdep_var` writes the `nfixedargs` field declared here.
- The trampoline size must match the instruction sequence written in `ffi_prep_closure_loc`.

## Risks
- The extra CIF field creates an ABI dependency between this target header and generic `libffi` code that allocates or copies `ffi_cif`.
- Variadic correctness depends on callers setting `nfixedargs` consistently with the target ABI.

## Test/Build Signals
- Direct inclusion is forbidden, which prevents common configuration mistakes.
- The presence of target-specific variadic support is a cue that both fixed-arity and variadic test matrices are needed for OpenRISC.
