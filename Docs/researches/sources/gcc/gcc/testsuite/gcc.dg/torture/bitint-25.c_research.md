# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-25.c

## Purpose
- Verifies basic round-trip conversions between `_Float16` and wide `_BitInt` types for small exactly representable values.
- Uses `volatile` storage to keep conversions observable at runtime.

## Important APIs/Data Structures
- `volatile _Float16 s[]` and `u[]`
- `volatile _BitInt` and `volatile unsigned _BitInt` arrays for 135, 192, and 575 bits.
- No helper functions; all logic is in `main`.

## Control Flow
- For each enabled width, `main` loops over four values and checks both directions:
- `_BitInt` to `_Float16`
- `_Float16` to `_BitInt`
- A failed comparison aborts immediately.

## Dependencies
- `target { bitint && float16_runtime }`
- `dg-add-options float16`
- `__FLT16_MANT_DIG__ == 11`

## Integration Points
- Runtime coverage for targets that expose `_Float16` execution support.
- Serves as a minimal conversion sanity check without involving extreme values or rounding-edge tables.

## Risks
- `_Float16` support is highly target-specific.
- Optimizers may constant-fold small conversions aggressively, hence the use of `volatile`.
- Unsigned casts from `_Float16` rely on exact representation of the chosen constants.

## Test/Build Signals
- GNU C23 mode via `-std=gnu23`.
- Requires both `bitint` and `float16_runtime`.
- Expensive-run and LTO skip directives are present.
