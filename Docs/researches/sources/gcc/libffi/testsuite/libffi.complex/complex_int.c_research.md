# Research: sources/gcc/libffi/testsuite/libffi.complex/complex_int.c

## Purpose
Checks nonstandard complex libffi descriptors by defining custom `ffi_type_complex_sint` and `ffi_type_complex_uchar` values in the test itself and then using one of them in `ffi_call`.

## Important APIs/Data Structures
- `f_complex`: transforms a `_Complex int` and updates an `int *` side effect.
- `FFI_COMPLEX_TYPEDEF`: local macro that constructs new complex `ffi_type` descriptors from an existing scalar `ffi_type` and an alignment probe struct.
- `ffi_type_complex_sint` and `ffi_type_complex_uchar`: custom complex descriptors instantiated by the macro.

## Control Flow
1. Use `FFI_COMPLEX_TYPEDEF` to synthesize complex descriptors for `_Complex int` and `_Complex unsigned char`.
2. Prepare a CIF whose first argument and return type use `ffi_type_complex_sint`.
3. Invoke `f_complex` through `ffi_call`, print the transformed complex value plus side-effect state, and verify the expected real/imaginary parts.

## Dependencies
- Depends on `ffitest.h`, `ffi.h`, and `<complex.h>`.
- Relies on `offsetof`-based alignment calculation inside the descriptor macro, which mirrors how libffi describes complex types internally.
- Uses only caller-side `ffi_call`; closures are not involved.

## Integration Points
- Demonstrates that libffi’s public `ffi_type` model can express complex types beyond the built-in float/double/long-double set.
- Useful for embedders that need custom complex descriptors for unusual scalar bases.
- Provides local documentation of how complex `ffi_type` descriptors are assembled.

## Risks
- If the synthesized alignment is wrong, calls may misbehave even though the descriptor looks structurally correct.
- The file only uses the signed-int complex descriptor in the call path; the unsigned-char variant is defined but not exercised directly.
- Custom descriptor support depends on the backend honoring the public `ffi_type` contract for complex aggregates.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "-2,8i 2,8i, x 1234 1234, y 11110 11110" `.
- Includes: `ffitest.h`, `ffi.h`, `complex.h`.
