# Research: sources/gcc/libgcc/soft-fp/floatbitintxf.c

## Purpose
This file implements `__floatbitintxf` to convert an arbitrary-precision `_BitInt` limb sequence into IEEE extended precision. It reduces the wide integer to a native carrier plus an exponent shift, then reuses the standard integer-to-float path.

## Important APIs/data structures
Important interfaces are `FP_FROM_BITINT`, `FP_FROM_INT_E`, `FP_PACK_RAW_E`, and overflow helpers like `_FP_OVERFLOW_SEMIRAW` or `_FP_PACK_SEMIRAW`. Some wide-format variants also define a local `TItype` fallback when the target does not expose TImode directly.

## Control flow
The function first extracts a bounded integer `iv` and residual `shift` from the limb array, initializes round mode, converts `iv` with `FP_FROM_INT_E`, then adjusts the internal exponent by `shift`. If the shifted exponent would exceed the destination range, it explicitly forces the semiraw representation to infinity before packing the final value.

## Dependencies
It includes `soft-fp.h`, `extended.h`, and `bitint.h` and is gated by `__BITINT_MAXWIDTH__`. The file depends on `bitint.h` for precision reduction and on the destination format header for exponent limits such as `_FP_EXPMAX_E`.

## Integration points
These helpers extend the classic soft-fp runtime to C23 `_BitInt` inputs without requiring a full arbitrary-precision floating encoder for binary formats. They integrate naturally with the existing integer-to-float macros, so rounding and exception policy stays consistent with the rest of libgcc.

## Risks
The subtle behavior is in the handoff between `FP_FROM_BITINT` and the manual exponent bump: an incorrect `shift` or overflow threshold changes the magnitude by powers of two. Wide formats also rely on local `TItype` compatibility shims, which are easy to break on 32-bit targets.

## Test/build signals
Build signals include the `_BitInt` guard set `__BITINT_MAXWIDTH__` and the presence of explicit overflow-to-infinity handling. No dedicated tests are embedded here; expected coverage comes from `_BitInt` conversion test cases and target builds.
