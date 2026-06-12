# Research: sources/gcc/libgcc/config/rs6000/_dd_to_kf.c

## Purpose
Instantiates the Decimal64-to-IEEE-128 conversion helper for rs6000 targets where `long double` is IEEE 128-bit.

## Important APIs/data structures
- Defines `FINE_GRAINED_LIBRARIES`, `L_dd_to_kf`, and `WIDTH 64`.
- Includes `dfp-bit.c`, which supplies the actual conversion body.

## Control flow
- No local algorithm is present; the file is a configuration wrapper that selects one `dfp-bit.c` conversion entry point.

## Dependencies
- Requires both `__LONG_DOUBLE_128__` and `__LONG_DOUBLE_IEEE128__`.
- Depends on `dfp-bit.c` for decimal floating-point conversion logic.

## Integration points
- Produces the libgcc routine used when converting Decimal64 values into the target's IEEE quad representation.

## Risks
- Misconfigured `long double` mode hard-fails at compile time.
- Functional behavior is inherited from `dfp-bit.c`, so local risk is mostly configuration drift.

## Test/build signals
- Build signal is successful preprocessing under IEEE-128 `long double`.
- Runtime coverage should include normal values, zeros, infinities, NaNs, and rounding-sensitive Decimal64 inputs.

