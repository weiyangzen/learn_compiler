# Research: sources/gcc/libffi/src/metag/ffitarget.h

## Purpose
Defines Meta-specific ABI metadata and closure configuration for libffi.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: native word-sized carriers.
- `enum ffi_abi`: single `FFI_SYSV` ABI.
- `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE 48`, `FFI_NATIVE_RAW_API`.

## Control flow
No executable logic is present. The important contract is that closures are supported and require 48 bytes of trampoline storage, matching the Meta trampoline template.

## Dependencies
Must be included via `ffi.h`.

## Integration points
Used by `sources/gcc/libffi/src/metag/ffi.c` and `sysv.S` to size and advertise closure support.

## Risks
If the trampoline-size constant diverges from the template used by `ffi_init_trampoline`, closures will execute invalid code or miss required cache flushes.

## Test/build signals
Validation is indirect via successful Meta closure setup and outbound-call behavior.
