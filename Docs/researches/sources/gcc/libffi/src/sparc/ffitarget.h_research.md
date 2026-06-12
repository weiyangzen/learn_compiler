# Research: sources/gcc/libffi/src/sparc/ffitarget.h

## Purpose
This header defines SPARC-specific ABI selection, target capability macros, variadic support metadata for SPARC64, and trampoline sizing.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`
- `ffi_abi`:
  - `FFI_V8` on 32-bit SPARC
  - `FFI_V9` on SPARC64
- Feature macros:
  - `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION`
  - `FFI_TARGET_HAS_COMPLEX_TYPE`
  - `FFI_TARGET_SPECIFIC_VARIADIC` on SPARC64
  - `FFI_EXTRA_CIF_FIELDS unsigned int nfixedargs` on SPARC64
  - `FFI_CLOSURES`
  - `FFI_GO_CLOSURES`
  - `FFI_NATIVE_RAW_API 0`
  - `FFI_TRAMPOLINE_SIZE` (`24` on SPARC64, `16` on v8)

## Control flow
There is no runtime logic. Preprocessor checks derive `SPARC64` from compiler macros and choose the ABI enumeration accordingly. SPARC64 additionally enables target-owned variadic handling through `nfixedargs`.

## Dependencies
- Must be included via `ffi.h`.
- Consumed by `sparc/ffi.c`, `sparc/ffi64.c`, and the `v8.S`/`v9.S` assembly files.

## Integration points
- `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION` tells generic CIF preparation to leave stack-byte computation to the SPARC backends.
- `nfixedargs` is used by SPARC64 closure and call logic to distinguish named and variadic arguments for FP-register eligibility.
- Trampoline size governs closure layout in both C and assembly.

## Risks
- ABI selection is compile-time only; incorrect target detection would swap in the wrong entire calling convention.
- SPARC64 variadic handling depends on the extra CIF field being preserved across all public setup paths.

## Test/build signals
- The header explicitly enables complex-type support and Go closures.
- The split between v8 and v9 ABI definitions signals that both backends are intentionally maintained.
