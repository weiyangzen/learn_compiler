# Research: sources/gcc/libffi/src/microblaze/ffitarget.h

## Purpose
Defines MicroBlaze-specific libffi ABI types and closure configuration.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: native word-sized argument carriers.
- `enum ffi_abi`: single `FFI_SYSV` ABI.
- `FFI_CLOSURES`, `FFI_NATIVE_RAW_API`, `FFI_TRAMPOLINE_SIZE (4*8)`.

## Control flow
No runtime logic. The header mainly tells libffi that MicroBlaze supports closures and reserves 32 bytes for each trampoline.

## Dependencies
Must be included via `ffi.h`.

## Integration points
Used by `sources/gcc/libffi/src/microblaze/ffi.c` and `sysv.S`. The trampoline-size constant must match the instruction sequence emitted by `ffi_prep_closure_loc`.

## Risks
A mismatch between macro size and emitted instructions would break closure execution or cache management performed elsewhere.

## Test/build signals
Runtime validation is indirect through successful closure setup and general ABI conformance tests.
