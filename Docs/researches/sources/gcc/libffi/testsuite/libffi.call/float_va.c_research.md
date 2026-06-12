# Research: sources/gcc/libffi/testsuite/libffi.call/float_va.c

## Purpose
Variadic floating-point ABI test. It verifies both fixed and variadic `double` arguments are marshalled correctly through `ffi_prep_cif_var`, even on ABIs where variadic FP calling conventions differ from fixed signatures.

## Important APIs/Data Structures
- Variadic target `float_va_fn(unsigned int x, double y, ...)`.
- Uses `ffi_prep_cif_var` rather than `ffi_prep_cif`.
- `arg_types`, `values`, and `doubles` arrays model the fixed and variadic arguments.

## Control Flow
- First directly calls and ffi-calls `float_va_fn(0, 2.0)` with no actual variadic operands, verifying the fixed portion still uses the variadic ABI.
- Then repeats with `float_va_fn(2, 2.0, 3.0, 4.0)`, building a four-argument variadic CIF and checking the summed return value.
- Prints both the function's internal trace and the direct/ffi summaries.

## Dependencies
- `<stdarg.h>` and `ffitest.h`.
- libffi support for variadic CIF preparation.

## Integration Points
- Specifically motivated by ABI differences on ARM VFP, as noted in the source comment.
- Serves as focused coverage for consumers that rely on C varargs through libffi.

## Risks
- Variadic ABI handling is among the most target-specific areas of libffi.
- The test currently covers only `double` variadics, not mixed variadic type lists.

## Test/Build Signals
- Uses embedded `dg-output` directives to assert the exact printed trace from both direct and ffi calls.
- `CHECK_DOUBLE_EQ` validates the numeric result after each ffi invocation.
