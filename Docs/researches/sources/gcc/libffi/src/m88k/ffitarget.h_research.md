# Research: sources/gcc/libffi/src/m88k/ffitarget.h

## Purpose
Declares the OpenBSD/m88k libffi ABI and closure configuration.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: word-sized carriers.
- `enum ffi_abi`: `FFI_OBSD` only, and also the default ABI.
- `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE 0x14`, `FFI_NATIVE_RAW_API`.

## Control flow
No runtime logic. The main role is to advertise the OpenBSD-specific ABI and the 20-byte trampoline size used by closure setup.

## Dependencies
Included through `ffi.h`. Assumes only the OpenBSD variant of the m88k backend is supported.

## Integration points
Used by `sources/gcc/libffi/src/m88k/ffi.c` and `obsd.S`.

## Risks
Because the ABI enum is OpenBSD-specific, reusing this header for other m88k systems without backend changes would be incorrect. Trampoline-size mismatches would immediately break closures.

## Test/build signals
Correctness is validated indirectly via outbound-call and closure tests on OpenBSD/m88k.
