# Research: sources/gcc/libffi/src/m68k/ffitarget.h

## Purpose
Defines Motorola 68K ABI metadata and closure support flags for libffi.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: word-sized argument carriers.
- `enum ffi_abi`: single `FFI_SYSV` ABI.
- `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE 16`, `FFI_NATIVE_RAW_API`.

## Control flow
No runtime logic. The main effect is enabling closure code and fixing trampoline storage to 16 bytes, matching the emitted m68k trampoline sequence.

## Dependencies
Must be included through `ffi.h`.

## Integration points
Consumed by `sources/gcc/libffi/src/m68k/ffi.c` and `sysv.S`. The trampoline-size macro is used by closure setup and cache flushing.

## Risks
If trampoline size or closure enablement diverges from the implementation, generated trampolines will be truncated or overflushed.

## Test/build signals
Validation is indirect through successful closure creation and outbound calls on m68k targets.
