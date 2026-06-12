# Research: sources/gcc/libffi/testsuite/libffi.call/float4.c

## Purpose
Regression test for passing and returning a denormal `double` value exactly, while also checking that the return buffer is not overrun.

## Important APIs/Data Structures
- `value_type` union with byte view and `CANARY` pattern.
- Test function `dblit(double)` returns its argument unchanged.
- Uses `DBL_MIN / 2` to construct a denormal.

## Control Flow
- Prepares a one-argument, one-return `double` CIF.
- Writes the denormal input and fills the second union slot with canary bytes.
- Calls `dblit` via `ffi_call`, then requires exact equality with the direct return value and checks every canary byte.

## Dependencies
- `ffitest.h` and `<float.h>`.
- On Alpha targets it requests `-mieee` through a DejaGnu directive.

## Integration Points
- Extends the return-value canary pattern from `float1.c` to denormal handling.
- Exact comparison is intentional because no arithmetic beyond identity is performed.

## Risks
- Denormal handling is architecture- and mode-sensitive.
- The test is narrow: it checks identity transport, not arithmetic on denormals.

## Test/Build Signals
- Success requires exact bit-preserving behavior plus intact canary bytes.
- The Alpha-specific `dg-options` line signals prior sensitivity to that architecture's FP mode.
