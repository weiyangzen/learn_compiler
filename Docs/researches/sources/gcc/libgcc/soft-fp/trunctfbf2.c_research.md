# Research: sources/gcc/libgcc/soft-fp/trunctfbf2.c

## Purpose
Implements `__trunctfbf2`, a soft-fp conversion helper that narrows `IEEE quad` values into `bfloat16` values while preserving IEEE-style rounding and exception behavior through the shared macro layer.

## Important APIs/data structures
Exports `BFtype __trunctfbf2 (TFtype a)`. It uses `FP_DECL_Q (A)`, `FP_DECL_B (R)`, `FP_UNPACK_SEMIRAW_Q`, `FP_TRUNC`, and `FP_PACK_SEMIRAW_B`.

## Control flow
The function initializes the rounding mode, unpacks the quad input in semi-raw form, chooses `FP_TRUNC (B, Q, 1, 4, R, A)` on smaller word targets or `FP_TRUNC (B, Q, 1, 2, R, A)` on 64-bit-word targets, then packs the bfloat16 result and handles exceptions.

## Dependencies
Depends on `soft-fp.h`, `brain.h`, and `quad.h`. The file relies on `quad.h` to describe whether quad precision uses two or four machine words, then feeds that layout into the generic truncation macros.

## Integration points
This runtime helper connects the widest IEEE format handled by this subset to the smallest bfloat16 format. It therefore depends heavily on `quad.h` correctly modeling the target’s `TFtype` layout.

## Risks
Precision loss is extreme here, so inexact results are expected rather than exceptional. The main maintenance risks are wrong word-count selection, mis-propagated NaN payloads, and incorrect underflow/overflow transitions in `FP_TRUNC`.

## Test/build signals
The `_FP_W_TYPE_SIZE < 64` branch is the main build signal: the same source is meant to build correctly against both four-word and two-word quad representations. There are no local assertions beyond what the shared macros already provide.
