# Research: sources/gcc/libgcc/soft-fp/truncdfhf2.c

## Purpose
Implements `__truncdfhf2`, a soft-fp conversion helper that narrows `IEEE double` values into `IEEE half` values while preserving IEEE-style rounding and exception behavior through the shared macro layer.

## Important APIs/data structures
Exports `HFtype __truncdfhf2 (DFtype a)`. It uses `FP_DECL_D (A)`, `FP_DECL_H (R)`, `FP_UNPACK_SEMIRAW_D`, `FP_TRUNC`, and `FP_PACK_SEMIRAW_H`.

## Control flow
Execution is linear: initialize rounding mode, unpack the source double, choose a one-word or two-word source-width instantiation of `FP_TRUNC`, pack the half result, and flush exceptions through the target hook.

## Dependencies
Depends on `soft-fp.h`, `half.h`, and unlisted `double.h`. The file does not implement rounding directly; it delegates to the shared `FP_TRUNC` and pack machinery.

## Integration points
This helper is one of the standard libgcc narrowing routines used for software conversions into half precision. It sits on top of whichever `double.h` implementation the target supplies and therefore bridges target-specific double layout to the common half-precision front-end.

## Risks
The destination has a much smaller exponent and mantissa than the source, so overflow, underflow, inexact results, and NaN quieting are all routine cases rather than rare edges. Any bug in the word-count selection would damage both normal rounding and subnormal formation.

## Test/build signals
The compile-time branch on `_FP_W_TYPE_SIZE` is the key build signal, showing that this source is parameterized over host word size rather than hard-coding a single double layout. No local tests are embedded in the file.
