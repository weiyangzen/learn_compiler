# Research: sources/gcc/libffi/src/s390/ffitarget.h

## Purpose
This header defines the S/390 libffi ABI enum, word-sized types, and target capability macros for stack allocation, complex types, closures, Go closures, and trampoline size.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`
- `ffi_abi` with `FFI_SYSV`
- Feature macros:
  - `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION`
  - `FFI_TARGET_HAS_COMPLEX_TYPE`
  - `FFI_CLOSURES`
  - `FFI_GO_CLOSURES`
  - `FFI_TRAMPOLINE_SIZE` (`32` on s390x, `16` on 31-bit)
  - `FFI_NATIVE_RAW_API 0`

## Control flow
No runtime logic exists here. Preprocessor logic only detects `__s390x__` and defines `S390X`, which affects trampoline size and downstream ABI choices.

## Dependencies
- Must be included through `ffi.h`.
- Consumed by `s390/ffi.c`, `s390/internal.h`, and `s390/sysv.S`.

## Integration points
- `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION` tells generic CIF preparation not to compute `cif->bytes`; the s390 backend owns that completely.
- `FFI_TARGET_HAS_COMPLEX_TYPE` enables complex-type handling in the generic layers and in the s390 backend.
- Trampoline size controls closure layout for both the C emitter and assembly entry.

## Risks
- Any mismatch between trampoline size and the actual code template in `ffi_prep_closure_loc` would corrupt closure metadata offsets.
- Because stack-space allocation is target-owned, this header's macro selection directly changes which code path prepares CIFs.

## Test/build signals
- The header explicitly supports closures and Go closures on both 31-bit and 64-bit S/390.
- The split trampoline-size constants signal architecture-width-dependent closure testing.
