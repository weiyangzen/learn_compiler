# Research: sources/gcc/libgcc/config/rs6000/_kf_to_td.c

## Purpose
Instantiates IEEE-128 to Decimal128 conversion for rs6000.

## Important APIs/data structures
- Defines `L_kf_to_td` with `WIDTH 128`.
- Uses `dfp-bit.c` for the actual converter.

## Control flow
- No local executable algorithm beyond selecting the generic converter variant.

## Dependencies
- Requires IEEE-128 `long double`.
- Depends on `dfp-bit.c`.

## Integration points
- Produces the runtime entry point for converting IEEE quad values to Decimal128.

## Risks
- Limited local risk; behavior is almost entirely delegated to the shared conversion engine.

## Test/build signals
- Build should verify the right symbol is emitted; runtime tests should confirm round-trip stability with Decimal128 values.

