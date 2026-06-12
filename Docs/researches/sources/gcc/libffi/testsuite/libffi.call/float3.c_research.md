# Research: sources/gcc/libffi/testsuite/libffi.call/float3.c

## Purpose
Verifies that libffi handles the same floating-point types correctly when their order changes in the parameter list. This catches ABI bugs tied to register assignment order.

## Important APIs/Data Structures
- Test functions `floating_1(float, double, long double)` and `floating_2(long double, double, float)`, both returning `double`.
- One `ffi_cif` is reused with different argument arrays.
- Uses `DBL_EPSILON` for comparisons.

## Control Flow
- First configures a CIF for `(float, double, long double)`, calls `floating_1` directly and through `ffi_call`, and checks the difference.
- Reorders the `args` and `values` arrays to `(long double, double, float)`, prepares the CIF again, calls `floating_2`, and checks again.

## Dependencies
- `ffitest.h`, `<float.h>`, and `<math.h>`.

## Integration Points
- Complements `float.c` by turning one mixed-FP signature into two ordering-specific subtests.
- Useful on ABIs that partition FP arguments into registers by sequence and class.

## Risks
- Long-double behavior remains target-sensitive.
- Reusing the same `ffi_cif` is fine here, but future edits could accidentally rely on stale state if the re-preparation step were removed.

## Test/Build Signals
- The test is silent on success beyond process exit.
- Two independent `ffi_prep_cif` calls within one file show that argument order itself is the coverage target.
