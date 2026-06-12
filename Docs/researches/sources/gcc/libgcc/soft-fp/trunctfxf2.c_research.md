# Research: sources/gcc/libgcc/soft-fp/trunctfxf2.c

## Purpose
Implements `__trunctfxf2`, a soft-fp conversion helper that narrows `IEEE quad` values into `IEEE extended` values while preserving IEEE-style rounding and exception behavior through the shared macro layer.

## Important APIs/data structures
Exports `XFtype __trunctfxf2 (TFtype a)`. Internally it uses `FP_DECL_Q`, `FP_DECL_E`, `FP_UNPACK_SEMIRAW_Q`, `FP_TRUNC`, and `FP_PACK_SEMIRAW_E`.

## Control flow
The function initializes the rounding mode, unpacks the quad source, chooses `FP_TRUNC (E, Q, 4, 4, R, A)` on smaller-word hosts or `FP_TRUNC (E, Q, 2, 2, R, A)` on 64-bit-word hosts, then packs the extended result and handles exceptions.

## Dependencies
Depends on `soft-fp.h`, unlisted `extended.h`, and `quad.h`. It uses the common conversion machinery but with destination/source widths that are both multiword on some hosts.

## Integration points
This helper bridges two wide formats rather than a wide format to a tiny one. It is therefore a good integration point for checking that the shared truncation logic can narrow precision while keeping a relatively large exponent range and multiword fraction layout.

## Risks
Because both source and destination can be multiword, a parameter mistake here can corrupt word ordering as well as numerical rounding. The file also depends on `extended.h` semantics that are only referenced indirectly through macros in this subset.

## Test/build signals
The matching `(4, 4)` versus `(2, 2)` instantiations are the key build signal. They show that the source and destination are both expected to scale with host word size rather than staying fixed-width in terms of soft-fp words.
