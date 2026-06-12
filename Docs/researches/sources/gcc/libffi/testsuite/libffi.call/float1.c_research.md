# Research: sources/gcc/libffi/testsuite/libffi.call/float1.c

## Purpose
Regression test for returning a `double` from a function taking a `float`, with explicit protection against return-buffer overrun.

## Important APIs/Data Structures
- `value_type` union exposes a `double` and its backing bytes.
- `result[2]` reserves a second union as a canary region.
- `CANARY` byte pattern is written into `result[1]`.

## Control Flow
- Prepares a one-argument CIF from `float` to `double`.
- Sets the canary bytes in `result[1]`.
- Calls `dblit(float)` via `ffi_call` into `result[0].d`.
- Compares the returned value to the direct call within `DBL_EPSILON` and then verifies the canary bytes are untouched.

## Dependencies
- `ffitest.h`, `<float.h>`, and `<math.h>`.

## Integration Points
- Focuses specifically on return-value marshalling safety, complementing the general FP argument tests.
- The canary pattern is a reusable idiom across return-value regression tests in libffi.

## Risks
- It assumes `DBL_EPSILON` is an appropriate tolerance for the direct-vs-ffi path.
- The primary bug class here is memory overwrite, so failures may manifest as either wrong values or corrupted canary bytes.

## Test/Build Signals
- A pass requires both numeric agreement and intact canary bytes.
- The source comment explicitly marks it as a buffer-overrun regression test.
