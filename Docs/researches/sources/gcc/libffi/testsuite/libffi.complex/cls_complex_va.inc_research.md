# Research: sources/gcc/libffi/testsuite/libffi.complex/cls_complex_va.inc

## Purpose
Shared variadic complex test that first calls a real variadic function via `ffi_call` and then routes the same CIF through closure code, verifying that variadic complex arguments survive both paths.

## Important APIs/Data Structures
- `cls_variadic`: real variadic function that consumes two `_Complex T_C_TYPE` values from a `va_list` and prints them with a caller-provided format string.
- `cls_complex_va_fn`: closure callback that receives a format string plus two complex values and prints them directly, returning the `printf` character count.
- `ffi_prep_cif_var`: key libffi API here, since the signature has one fixed argument and two variadic complex arguments.
- `gComplexValue1` and `gComplexValue2`: globals used to confirm the closure observed the variadic payloads correctly.

## Control Flow
1. Prepare a variadic CIF with one fixed `char *` parameter and two complex variadic parameters.
2. Invoke `cls_variadic` with `ffi_call`, capture the `printf` character count, and check it against the expected value.
3. Prepare a closure for the same CIF, call it using a real variadic function pointer type, and verify both the globals and the return count.

## Dependencies
- Depends on `ffitest.h`, `<complex.h>`, `<stdarg.h>`, and standard I/O headers.
- Relies on variant macros from a wrapper include for concrete complex type selection and printing conversion.
- Exercises libffi variadic support, which is often more fragile than fixed-arity call support.

## Integration Points
- Shared by the `cls_complex_va_*` wrappers.
- Connects libffi’s variadic CIF support with complex-number marshaling and closure execution.
- Provides a close analog to language runtimes that must call or implement C variadic APIs involving nontrivial scalar types.

## Risks
- Variadic calling conventions can differ substantially from fixed-arity conventions, especially for floating-point and complex values.
- The closure callback is not itself variadic; it depends on libffi to present the promoted arguments correctly.
- Return-count checking is useful but secondary; the real signal is whether the printed complex values and globals match the call inputs.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `ffitest.h`, `stdio.h`, `stdlib.h`, `stdarg.h`, `complex.h`.
