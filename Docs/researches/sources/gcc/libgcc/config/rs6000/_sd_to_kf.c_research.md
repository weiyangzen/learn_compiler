# Research: sources/gcc/libgcc/config/rs6000/_sd_to_kf.c

## Purpose
Instantiates Decimal32-to-IEEE-128 conversion for rs6000.

## Important APIs/data structures
- Defines `L_sd_to_kf` with `WIDTH 32` and includes `dfp-bit.c`.

## Control flow
- No local runtime flow; the file selects the right generic conversion routine.

## Dependencies
- Requires IEEE-128 `long double`.
- Depends on `dfp-bit.c`.

## Integration points
- Produces the libgcc helper for widening Decimal32 values to PowerPC IEEE quad.

## Risks
- Local risk is mainly wrong preprocessor gating or symbol instantiation.

## Test/build signals
- Runtime tests should cover decimal special values, small normals, and rounding-sensitive inputs.

