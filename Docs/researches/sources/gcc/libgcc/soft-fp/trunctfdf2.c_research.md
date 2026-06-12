# Research: sources/gcc/libgcc/soft-fp/trunctfdf2.c

## Purpose
Implements `__trunctfdf2`, a soft-fp conversion helper that narrows `IEEE quad` values into `IEEE double` values while preserving IEEE-style rounding and exception behavior through the shared macro layer.

## Important APIs/data structures
Exports `DFtype __trunctfdf2 (TFtype a)`. It uses `FP_DECL_Q`, `FP_DECL_D`, `FP_UNPACK_SEMIRAW_Q`, `FP_TRUNC`, and `FP_PACK_SEMIRAW_D`.

## Control flow
The path is linear: initialize rounding state, unpack the quad operand, select `FP_TRUNC (D, Q, 2, 4, R, A)` on small-word targets or `FP_TRUNC (D, Q, 1, 2, R, A)` on 64-bit-word targets, repack the double result, and handle exceptions.

## Dependencies
Depends on `soft-fp.h`, unlisted `double.h`, and `quad.h`. All real conversion semantics come from the shared truncation core once the file supplies the correct source and destination word counts.

## Integration points
This helper is the standard software narrowing path from quad to double precision. Because `DFtype` is unlisted here while `quad.h` is listed, the file acts as a narrow bridge from a fully visible source format description to a destination front-end that is only referenced through macros.

## Risks
The destination still has a wide exponent and mantissa, so many values survive intact, but all discarded low quad bits must be rounded consistently. A bug in the source-word-count parameters would be catastrophic because it would misplace the boundary between retained and discarded bits.

## Test/build signals
The split between `(2, 4)` and `(1, 2)` arguments to `FP_TRUNC` is the main portability indicator. Like other soft-fp wrappers, this source has no standalone tests and relies on the common runtime validation surface.
