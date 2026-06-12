# Research: sources/gcc/libgcc/soft-fp/truncxfhf2.c

## Purpose
Implements `__truncxfhf2`, a soft-fp conversion helper that narrows `IEEE extended` values into `IEEE half` values while preserving IEEE-style rounding and exception behavior through the shared macro layer.

## Important APIs/data structures
Exports `HFtype __truncxfhf2 (XFtype a)`. It uses `FP_DECL_E`, `FP_DECL_H`, `FP_UNPACK_SEMIRAW_E`, a host-word-dependent `FP_TRUNC`, and `FP_PACK_SEMIRAW_H`.

## Control flow
Control flow is straightforward: initialize rounding state, unpack the extended input, truncate with `(1, 4)` or `(1, 2)` source width parameters, pack the half result, and deliver exceptions.

## Dependencies
Depends on `soft-fp.h`, `half.h`, and unlisted `extended.h`. Like the other conversion wrappers, it relies on the common truncation and packing macros rather than file-local logic.

## Integration points
This helper is the software path for extended-to-half conversion. It shares the same shape as the other wide-to-half helpers but depends on `extended.h` instead of `quad.h` to define the source representation.

## Risks
The main risks are incorrect source-word parameterization and indirect dependency on the exact extended-precision encoding chosen by the target. Since the destination is half precision, exponent overflow and subnormal formation are also central correctness concerns.

## Test/build signals
The `_FP_W_TYPE_SIZE` branch is the important build signal. No bespoke sanity checks are present, so this file trusts the soft-fp front-ends and the surrounding test suite to catch layout mismatches.
