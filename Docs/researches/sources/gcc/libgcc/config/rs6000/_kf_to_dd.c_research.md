# Research: sources/gcc/libgcc/config/rs6000/_kf_to_dd.c

## Purpose
Instantiates IEEE-128 to Decimal64 conversion for rs6000 IEEE `long double` configurations.

## Important APIs/data structures
- Defines `FINE_GRAINED_LIBRARIES`, `L_kf_to_dd`, and `WIDTH 64`.
- Pulls the implementation from `dfp-bit.c`.

## Control flow
- No direct runtime logic; preprocessing selects the relevant conversion routine in `dfp-bit.c`.

## Dependencies
- Requires IEEE-128 `long double`.
- Depends on `dfp-bit.c`.

## Integration points
- Supplies the libgcc helper used to narrow IEEE quad values into Decimal64.

## Risks
- Local risk is limited to wrong feature gating or symbol selection.

## Test/build signals
- Runtime checks should emphasize rounding and overflow-to-decimal edge cases plus NaN/infinity preservation.

