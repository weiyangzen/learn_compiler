# Research: sources/gcc/libffi/src/sh/ffitarget.h

## Purpose
This header defines the SuperH libffi ABI enum, argument word types, and closure-related target macros.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`
- `ffi_abi` with `FFI_SYSV`
- Feature macros:
  - `FFI_CLOSURES`
  - `FFI_TRAMPOLINE_SIZE 16`
  - `FFI_NATIVE_RAW_API 0`

## Control flow
No runtime logic exists here. The header simply exposes the target ABI identity and closure capabilities to generic libffi code and SH backends.

## Dependencies
- Must be included through `ffi.h`.
- Used by `sh/ffi.c` and `sh/sysv.S`.

## Integration points
- `FFI_TRAMPOLINE_SIZE` determines the size of the SH closure trampoline emitted in `ffi_prep_closure_loc`.
- `FFI_CLOSURES` enables generic closure wrappers and raw-closure fallback support.

## Risks
- Trampoline-size drift would desynchronize the inline trampoline emitted by the C backend and the closure object's field offsets.
- The header is minimal, so backend-specific assumptions live elsewhere; maintainers may overlook that this file still controls closure layout.

## Test/build signals
- The feature macros show SH supports closures but not a native raw API.
- The single-ABI enum indicates all policy branching happens in the backend implementation rather than via multiple ABI IDs.
