# Research: sources/gcc/libffi/src/avr32/ffitarget.h

## Purpose
This header defines libffi's public AVR32 target configuration. It supplies the AVR32 ABI enumeration, argument-word types, and closure/trampoline metadata, including an AVR32-specific extra CIF field for structure-return tracking.

## Important APIs/Data Structures
Important definitions are `ffi_arg`, `ffi_sarg`, enum `ffi_abi` with `FFI_SYSV`, `FFI_EXTRA_CIF_FIELDS unsigned int rstruct_flag`, `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE`, and `FFI_NATIVE_RAW_API`.

## Control Flow
The file is declarative. It establishes AVR32 as a single-ABI target and extends `ffi_cif` with `rstruct_flag`, which the backend uses to distinguish structure return handling from the general return-type flag.

## Dependencies
It depends on inclusion via `ffi.h` and is consumed directly by `src/avr32/ffi.c` and `src/avr32/sysv.S`. Its trampoline size must match the hard-coded 36-byte trampoline emitted in the C backend.

## Integration Points
The extra `rstruct_flag` is read by both the C call path and the assembly return logic. The public ABI enum also drives how callers select the AVR32 backend through the generic libffi API.

## Risks
Because structure-return handling is split between `cif->flags` and `cif->rstruct_flag`, mismatches between the two can produce confusing failures. The small header is therefore more semantically important than its size suggests.

## Test/Build Signals
Successful AVR32 backend compilation and correct structure-return tests are the main signals. Closure tests also confirm that the configured trampoline size and structure-return metadata match the implementation.
