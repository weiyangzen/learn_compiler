# Research: sources/gcc/libffi/testsuite/libffi.call/many_mixed.c

## Purpose
Mixed high-arity stress test with alternating `double` and `long int` values. It targets ABI classification when many floating-point and integer arguments coexist in one signature.

## Important APIs/Data Structures
- `many` takes 19 arguments with every third slot after index 2 being `long int`.
- Separate storage arrays `fa[19]` and `la[19]`.
- `args[19]` and `values[19]` are populated dynamically based on index pattern.

## Control Flow
- Loops over 19 positions, assigning each entry either `ffi_type_slong` or `ffi_type_double` plus the matching storage pointer.
- Prepares a CIF returning `double`.
- Calls `many` through libffi, computes the direct result with the same interleaving, and compares via `fabs`.

## Dependencies
- `ffitest.h`, `<float.h>`, and `<math.h>`.

## Integration Points
- Extends the `many.*` family from pure-float and pure-double into mixed-class argument pressure.
- Relevant for ABIs with separate integer and floating-point register banks.

## Risks
- The dynamic argument-table construction is concise but easy to misread because `fa` and `la` share indices while only one is meaningful at each slot.
- Uses `FLT_EPSILON` despite a `double` result.

## Test/Build Signals
- Failure aborts immediately.
- The 19-argument signature is intentionally large enough to force stack usage on most targets.
