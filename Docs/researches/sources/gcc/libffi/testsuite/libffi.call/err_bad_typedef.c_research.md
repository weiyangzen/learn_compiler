# Research: sources/gcc/libffi/testsuite/libffi.call/err_bad_typedef.c

## Purpose
Negative API test for `ffi_prep_cif`. It confirms libffi rejects an invalid `ffi_type` definition instead of silently accepting malformed type metadata.

## Important APIs/Data Structures
- Local `ffi_type badType = ffi_type_void;` is intentionally corrupted by forcing `size = 0`.
- Expects `ffi_prep_cif` to return `FFI_BAD_TYPEDEF`.

## Control Flow
- Initializes an empty argument-type array for a zero-argument function.
- Copies `ffi_type_void` into `badType`, zeroes its size, and passes it as the return type to `ffi_prep_cif`.
- Asserts that the return value is `FFI_BAD_TYPEDEF`.

## Dependencies
- `ffitest.h` and the libffi status code definitions.

## Integration Points
- Complements the many positive-path `ffi_prep_cif` tests in this directory by checking explicit error handling.
- Useful as API-contract coverage for consumers that build `ffi_type` graphs dynamically.

## Risks
- This only covers one malformed-type pattern; other invalid graphs may fail differently.
- The test assumes `ffi_type_void` is otherwise a valid baseline object to clone and corrupt.

## Test/Build Signals
- A passing run produces no extra output; the signal is purely the asserted status code.
- Runtime execution is required because the library must validate the type description dynamically.
