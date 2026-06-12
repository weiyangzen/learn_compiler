# Research: sources/gcc/libffi/testsuite/libffi.complex/return_complex1.inc

## Purpose
Shared regression body for a mixed-signature complex-returning function that adds together two complex values plus scalar float and unsigned-int inputs, verifying mixed scalar/complex argument handling on the caller side.

## Important APIs/Data Structures
- `return_c`: returns `c1 + fl2 + in3 + c4` as a complex value.
- `ffi_prep_cif`/`ffi_call`: caller-side invocation with four mixed arguments.
- `c1`, `fl2`, `in3`, `c4`: fixed literals chosen to keep result comparison simple.
- `T_FFI_TYPE`, `T_C_TYPE`, `T_CONV`: variant macros supplied by a wrapper include.

## Control Flow
1. Prepare a four-argument CIF with complex, float, unsigned int, and complex inputs.
2. Invoke `return_c` through `ffi_call` and then directly in C.
3. Print both complex results and require exact equality.

## Dependencies
- Depends on `ffitest.h`, `<complex.h>`, and a variant-specific type-definition include.
- Relies on libffi caller-side support for complex returns and the listed mixed signature.
- Uses direct C invocation as the reference behavior for comparison.

## Integration Points
- Shared by the precision-specific wrapper translation units.
- Provides caller-side complex return coverage with increasingly mixed signatures.
- Pairs naturally with the closure-based complex tests elsewhere in the directory.

## Risks
- Backends must agree on how scalar and complex arguments share registers or stack slots.
- The test uses only one data point, so it is good at ABI regressions but not at broad numeric fuzzing.
- This file does not involve closures.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `ffitest.h`, `complex.h`.
