# Research: sources/gcc/libffi/testsuite/libffi.complex/many_complex.inc

## Purpose
Shared stress test for a function that takes thirteen complex arguments, prints them all, and returns a signed combination of them, specifically to force libffi through register exhaustion and stack-spill paths for complex values.

## Important APIs/Data Structures
- `many`: native helper with thirteen `_Complex T_C_TYPE` parameters and one complex return value.
- `ffi_prep_cif` and `ffi_call`: prepare and execute a fixed-arity call with an unusually wide complex argument list.
- `ca[13]`: array of complex inputs used both for the libffi call and the direct C call comparison.

## Control Flow
1. Initialize thirteen complex inputs and parallel `args`/`values` arrays pointing at them.
2. Prepare a 13-argument CIF whose argument and return type are the selected complex descriptor.
3. Call `many` through `ffi_call`, then call it directly in C and compare the returned real and imaginary parts.

## Dependencies
- Depends on `ffitest.h`, `<complex.h>`, `<stdlib.h>`, and a precision-binding include.
- Relies on libffi support for large argument lists of homogeneous complex values.
- Uses `T_CONV` in diagnostics so the same source works for all precision variants.

## Integration Points
- Shared by the `many_complex_*` wrappers.
- Targets backend paths that only activate once enough complex arguments overflow preferred calling registers.
- Complements the smaller complex tests by exercising scale, not just type variety.

## Risks
- Large homogeneous argument lists often expose off-by-one stack layout or register-spill bugs.
- Only the return value is checked numerically; individual input prints help diagnosis but are not machine-checked beyond `dg-output` in wrappers.
- Targets with unusual complex calling rules may fail only at this argument count.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `ffitest.h`, `stdlib.h`, `complex.h`.
