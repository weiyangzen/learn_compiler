# Research: sources/gcc/libgcc/soft-fp/truncsfbf2.c

## Purpose
Implements `__truncsfbf2`, a soft-fp conversion helper that narrows `IEEE single` values into `bfloat16` values while preserving IEEE-style rounding and exception behavior through the shared macro layer.

## Important APIs/data structures
Exports `BFtype __truncsfbf2 (SFtype a)`. It uses `FP_DECL_S (A)`, `FP_DECL_B (R)`, `FP_UNPACK_SEMIRAW_S`, `FP_TRUNC (B, S, 1, 1, R, A)`, and `FP_PACK_SEMIRAW_B`.

## Control flow
The path is a compact semiraw conversion: initialize rounding mode, unpack the single operand, truncate to bfloat16 using the shared macro, pack the result, and handle exceptions.

## Dependencies
Depends on `soft-fp.h`, `brain.h`, and `single.h`. The actual narrowing semantics come from `FP_TRUNC` and the bfloat16 packing front-end.

## Integration points
This symbol is a common low-precision conversion hook for software bfloat16 support. It shares the same macro layer as the higher-precision conversions, so the compiler can reuse one consistent narrowing model across source types.

## Risks
Although the file is short, it still participates in quieting signaling NaNs, generating inexact on discarded mantissa bits, and producing subnormals or zeros in the destination. Those behaviors are invisible locally and therefore easy to break indirectly by editing the shared macros.

## Test/build signals
There are no word-count branches here because both source and destination fit in one soft-fp word under the assumptions encoded by `single.h` and `brain.h`. That simplicity is itself a useful build signal compared with the wider-format conversions.
