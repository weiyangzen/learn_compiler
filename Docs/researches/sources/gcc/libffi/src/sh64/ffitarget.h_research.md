# Research: sources/gcc/libffi/src/sh64/ffitarget.h

## Purpose
This header defines the SHmedia/SH64 libffi ABI enum, word types, extra CIF storage, and closure-related target macros.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`
- `ffi_abi` with `FFI_SYSV`
- `FFI_EXTRA_CIF_FIELDS long long flags2`
- Feature macros:
  - `FFI_CLOSURES`
  - `FFI_TRAMPOLINE_SIZE 32`
  - `FFI_NATIVE_RAW_API 0`

## Control flow
No runtime control flow exists. The most important declaration is `flags2`, which extends `ffi_cif` with extra SH64 register-class metadata used by both the C backend and assembly bridge.

## Dependencies
- Included through `ffi.h`.
- Used by `sh64/ffi.c` and `sh64/sysv.S`.

## Integration points
- `flags2` carries per-argument register-class bits separate from the main `flags` return-type field.
- `FFI_TRAMPOLINE_SIZE` must match the eight-word mixed SHcompact/SHmedia trampoline emitted by the backend.

## Risks
- Forgetting that SH64 uses both `flags` and `flags2` can lead to incomplete backend changes.
- Trampoline-size mismatches would corrupt closure field placement.

## Test/build signals
- The extra CIF field is a clear sign that SH64's assembly contract is richer than simpler backends.
- Closure support is enabled and therefore requires runtime-generated code coverage.
