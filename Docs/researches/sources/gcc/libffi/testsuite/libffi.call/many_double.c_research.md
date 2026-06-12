# Research: sources/gcc/libffi/testsuite/libffi.call/many_double.c

## Purpose
High-arity `double` calling test. It validates that thirteen `double` arguments and a `double` return survive `ffi_call` unchanged enough to reproduce a compound arithmetic expression.

## Important APIs/Data Structures
- `many(double ... x13) -> double`.
- `args[13]`, `values[13]`, and `fa[13]` arrays for libffi setup.
- Uses `FFI_DEFAULT_ABI` explicitly.

## Control Flow
- Initializes all arguments as doubles `0..12`.
- Prepares a thirteen-argument CIF with `ffi_type_double` entries.
- Invokes `many` through libffi, computes the direct result, and compares using `fabs(f - ff) < FLT_EPSILON`.

## Dependencies
- `ffitest.h`, `<float.h>`, and `<math.h>`.

## Integration Points
- Double-precision counterpart to `many.c`.
- The arithmetic mixes division and multiplication so argument-order corruption is more likely to show up than with a simple sum.

## Risks
- The first subexpression uses `f1 / f2` where `f1` is initialized to `0` and `f2` to `1`, which is fine, but the numeric tolerance is still based on `FLT_EPSILON` rather than `DBL_EPSILON`.
- The test emphasizes final numeric consistency, not low-level register placement.

## Test/Build Signals
- `abort()` on failure makes it a crisp runtime regression.
- The 13-argument count again signals register exhaustion coverage.
