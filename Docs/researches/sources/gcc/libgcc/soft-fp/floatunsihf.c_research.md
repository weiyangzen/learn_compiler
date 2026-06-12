# Research: sources/gcc/libgcc/soft-fp/floatunsihf.c

## Purpose
This file exports `__floatunsihf` to convert a fixed-width integer into IEEE half precision. It uses the generic `FP_FROM_INT_H` path rather than implementing format-specific normalization directly.

## Important APIs/data structures
Key interfaces are `FP_DECL_H`, `FP_FROM_INT_H`, `FP_PACK_RAW_H`, and the source-width constants `SI_BITS`. The source integer type can be signed or unsigned and may be as small as `SItype` or as wide as `TItype`.

## Control flow
The function constructs an internal soft-fp value from the integer input, optionally initializes round mode and exception tracking, packs the raw destination format, and returns it. Larger integer variants rely on the macro layer to round when the destination precision cannot represent the full source exactly.

## Dependencies
It includes `soft-fp.h` and `half.h` and inherits exception policy from local defines such as `no local override`. The wrapper depends on the target's machine mode typedefs and on the format header for packing rules.

## Integration points
GCC emits these routines when integer-to-floating conversions need a libgcc helper for the chosen destination format. Together, the files cover signed and unsigned source widths across bfloat16, half, single, double, and quad soft-fp formats.

## Risks
The major risk is loss of precision and the associated rounding/overflow behavior, which is entirely delegated to `FP_FROM_INT_H`. Local regressions would usually involve the wrong width macro or the wrong unsigned carrier type in the macro call.

## Test/build signals
Signals in the source include the chosen width constants `SI_BITS` and whether the file suppresses exception tracking with `FP_NO_EXCEPTIONS`. There are no embedded tests; runtime coverage must come from libgcc conversion tests and compiler-generated integer-to-float casts.
