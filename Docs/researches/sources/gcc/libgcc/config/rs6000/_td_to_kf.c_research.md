# Research: sources/gcc/libgcc/config/rs6000/_td_to_kf.c

## Purpose
Instantiates Decimal128-to-IEEE-128 conversion for rs6000.

## Important APIs/data structures
- Defines `L_td_to_kf` with `WIDTH 128`.
- Includes `dfp-bit.c` for the actual converter implementation.

## Control flow
- The file only configures and includes shared conversion logic.

## Dependencies
- Requires IEEE-128 `long double`.
- Depends on `dfp-bit.c`.

## Integration points
- Supplies the libgcc conversion entry point from Decimal128 into IEEE quad.

## Risks
- Any behavior issue is likely in the shared conversion backend rather than this wrapper.

## Test/build signals
- Valuable tests include large Decimal128 exponents, exact powers of ten, NaNs, and infinities.

