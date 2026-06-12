# Research: sources/gcc/libgcc/config/rs6000/_kf_to_sd.c

## Purpose
Instantiates IEEE-128 to Decimal32 conversion for rs6000 targets.

## Important APIs/data structures
- Defines `L_kf_to_sd` with `WIDTH 32` and includes `dfp-bit.c`.

## Control flow
- Pure wrapper; implementation lives in the included generic decimal-float conversion source.

## Dependencies
- Requires IEEE-128 `long double`.
- Depends on `dfp-bit.c`.

## Integration points
- Used when libgcc must convert PowerPC IEEE quad values to Decimal32.

## Risks
- Narrowing to Decimal32 makes rounding and overflow semantics especially sensitive to the underlying shared conversion code.

## Test/build signals
- Strong tests include values that overflow Decimal32, midpoint rounding cases, and special values.

