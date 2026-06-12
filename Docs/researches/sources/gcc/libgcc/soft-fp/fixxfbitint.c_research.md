# Research: sources/gcc/libgcc/soft-fp/fixxfbitint.c

## Purpose
This file implements `__fixxfbitint` to convert a IEEE extended precision input into a signed or unsigned variable-precision `_BitInt` limb array. Unlike the fixed-width conversion wrappers, it must mediate between the floating operand and an arbitrary destination precision described by `rprec`.

## Important APIs/data structures
The important interfaces are `UBILtype *r`, `SItype rprec`, `FP_TO_INT_E`, and the final `FP_TO_BITINT` materialization step. The function also computes `arprec`, `rn`, `rsize`, `rsigned`, `ovf`, and `shift` to describe how much of the result can be captured directly in the native carrier integer.

## Control flow
After initializing exceptions and raw-unpacking the source value, the function checks whether the requested precision exceeds the native carrier width, adjusts exponent or overflow bookkeeping when necessary, performs a bounded `FP_TO_INT_E` conversion, then expands that integer into the limb buffer with `FP_TO_BITINT`. This split avoids implementing full arbitrary-precision arithmetic in the wrapper while still honoring wide `_BitInt` destinations.

## Dependencies
It includes `soft-fp.h`, `extended.h`, and `bitint.h` and is gated by `__BITINT_MAXWIDTH__`. The file also relies on `bitint.h` helpers such as `BIL_TYPE_SIZE` and `FP_TO_BITINT` to map a scalar intermediate into the final limb representation.

## Integration points
These helpers are emitted for C23 `_BitInt` casts from binary floating formats where the target cannot use a direct hardware sequence. They sit between the classic soft-fp conversion macros and the newer arbitrary-precision limb utilities in `bitint.h`.

## Risks
The subtle area is the overflow and shift prepass for precisions wider than the native carrier type: if `A_e`, `rsigned`, or the shift threshold is miscomputed, the limb array can be off by a full power of two. The code is also exposed to target differences around `TI_BITS` fallback definitions and `_BitInt` availability.

## Test/build signals
Build signals include the explicit feature guards `__BITINT_MAXWIDTH__` and clean compilation against `bitint.h`. Runtime validation should come from `_BitInt` conversion tests; the file itself contains no assertions or standalone harness.
