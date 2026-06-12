# Research: sources/gcc/libga68/floor.c

## Purpose
This file provides a generic `floor` implementation template for `float`, `double`, and `long double`, adapted from gnulib so `libga68` can avoid a dependency on `libm`.

## Important APIs/Data Structures
The core API is the macro-selected `FUNC(DOUBLE x)` body, instantiated as `floorf`, `floor`, or `floorl` by `ga68-math.c`. Important compile-time parameters are `MANT_DIG`, `TWO_MANT_DIG`, and the `L_(literal)` suffix macro.

## Control Flow
The function copies the input through `volatile` temporaries to force rounding at each step on x87-like targets. Positive inputs below `1.0` return `+0.0`; other positive finite values below `2^(mantissa-1)` are rounded by adding and subtracting `TWO_MANT_DIG`, then adjusting downward if the rounded value exceeded the original. Negative values follow the symmetric path with subtraction/addition of `TWO_MANT_DIG` and a final decrement when needed.

## Dependencies
It only includes `<float.h>`, but relies on macro definitions from the including translation unit to select the target precision. The algorithm assumes IEEE-like radix-2 behavior and uses compile-time mantissa constants.

## Integration Points
`ga68-math.c` includes this file three times under different macro definitions. The exported symbols become part of `libga68.so`, replacing a would-be `libm` dependency for floor operations.

## Risks
This is template-style source, so accidental direct compilation would be wrong without the controlling macros. Behavior for unusual floating-point formats depends on the assumptions encoded in `MANT_DIG` and on the compiler honoring the `volatile` precision-dropping intent.

## Test/Build Signals
Successful builds should produce three symbols via `ga68-math.c` inclusion. Useful test signals are exact results around `0`, `-0`, integers, `0 < x < 1`, and values near powers of two where the `TWO_MANT_DIG` fast path is meant to avoid rounding artifacts.
