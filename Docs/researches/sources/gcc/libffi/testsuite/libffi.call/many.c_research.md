# Research: sources/gcc/libffi/testsuite/libffi.call/many.c

## Purpose
Stress test for passing many `float` arguments. It checks that libffi can marshal thirteen floating-point inputs and return their sum correctly.

## Important APIs/Data Structures
- Target `many(float ... x13) -> float`.
- Arrays `ffi_type *args[13]`, `void *values[13]`, and `float fa[13]`.
- Uses `ABI_NUM` to allow alternate ABI selection.

## Control Flow
- Fills all 13 argument descriptors as `ffi_type_float` and initializes `fa[i] = i`.
- Prepares a CIF for 13 float arguments and float return.
- Calls `many` via `ffi_call`, computes the direct-call result `ff`, and compares with `fabs(f - ff) < FLT_EPSILON`.

## Dependencies
- `ffitest.h`, `<float.h>`, and `<math.h>`.

## Integration Points
- Part of the high-argument-count coverage family along with `many_double.c` and `many_mixed.c`.
- Useful for ABIs that move from registers to stack after a limited number of FP arguments.

## Risks
- The test relies on a narrow epsilon despite summing many operands.
- It does not inspect intermediate argument placement, only the final aggregate result.

## Test/Build Signals
- Silent success with `exit(0)` and `abort()` on failure.
- The 13-argument signature is a deliberate register-pressure signal.
