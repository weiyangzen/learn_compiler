# Research: sources/gcc/libffi/src/tile/ffitarget.h

## Purpose
This header defines TILE-specific ABI types, the `FFI_UNIX` ABI enum, closure support, argument-slot sizing, and trampoline size for TILEPro and TILE-Gx.

## Important APIs/data structures
- Includes `<arch/abi.h>` to obtain `uint_reg_t` and `int_reg_t`
- `ffi_arg` / `ffi_sarg`
- `ffi_abi` with `FFI_UNIX`
- Feature macros:
  - `FFI_CLOSURES`
  - `FFI_SIZEOF_ARG` override (`8` on TILE-Gx, `4` on TILEPro)
  - `FFI_TRAMPOLINE_SIZE` varying by TILE variant and LP64 mode
  - `FFI_NATIVE_RAW_API 0`

## Control flow
There is no runtime logic. Preprocessor selection distinguishes TILE-Gx from TILEPro and chooses both slot size and trampoline bundle count accordingly.

## Dependencies
- Must be included through `ffi.h`.
- Consumed by `tile/ffi.c`.

## Integration points
- `FFI_SIZEOF_ARG` changes generic alignment and sizing behavior for this target.
- Trampoline size must match the number of emitted bundles in `ffi_prep_closure_loc`.

## Risks
- TILE-Gx always uses 8-byte argument slots even in 32-bit mode; forgetting that in other code would break register/stack packing.
- Trampoline-size computation depends on both architecture family and LP64 mode.

## Test/build signals
- The header shows distinct support for TILEPro versus TILE-Gx.
- Closure support is enabled, implying runtime code-generation tests are relevant.
