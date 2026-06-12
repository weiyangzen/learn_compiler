# Research: sources/gcc/libffi/src/csky/ffitarget.h

## Purpose
This header defines the CSKY target-facing libffi constants: the ABI enum, the scalar argument types, and trampoline sizing values that differ between CSKY ABI versions.

## Important APIs/Data Structures
- `ffi_arg` / `ffi_sarg` typedefs.
- `enum ffi_abi` with `FFI_SYSV` as the default ABI.
- ABI-sensitive constants:
  - `FFI_ASM_ARGREG_SIZE`
  - `TRAMPOLINE_SIZE`
  - `FFI_TRAMPOLINE_SIZE`
- Feature toggles:
  - `FFI_CLOSURES`
  - `FFI_NATIVE_RAW_API`

## Control Flow
- There is no runtime logic; the file controls conditional compilation.
- `__CSKYABIV2__` selects smaller register-save and trampoline sizes than ABI v1.
- `LIBFFI_ASM` omits C typedefs for assembly consumers.

## Dependencies
- Included via `ffi.h`.
- Shared by `csky/ffi.c` and `csky/sysv.S`.

## Integration Points
- `csky/ffi.c` uses the trampoline constants to patch closure trampolines and to size cache flushes.
- `csky/sysv.S` implements trampolines and register-save layouts that must match these constants exactly.
- The global libffi ABI validation relies on the enum values lining up with generic range checks and public API expectations.

## Risks
- ABI-version-dependent size macros are easy to desynchronize from `sysv.S`; such a mismatch would corrupt closure code or patched data words.
- `FFI_ASM_ARGREG_SIZE` influences how much incoming register state a closure trampoline must preserve, so it is part of the call ABI contract even though it is only a macro.

## Test/Build Signals
- The header has a compile-time inclusion guard and direct-include `#error`.
- Practical validation comes from building both ABI variants and running closure/call tests that stress trampoline execution.
