# Research: sources/gcc/gcc/config/m68k/m68k-modes.def

## Purpose
Customizes machine-mode definitions for M68K floating-point formats, especially canonical NaN representation and 80-bit extended precision.

## Important APIs/Data Structures
- `RESET_FLOAT_FORMAT (SF, motorola_single_format)`
- `RESET_FLOAT_FORMAT (DF, motorola_double_format)`
- `FRACTIONAL_FLOAT_MODE (XF, 80, 12, ieee_extended_motorola_format)`

## Control Flow
No procedural logic. The file is consumed by GCC mode-definition infrastructure to alter or define machine modes during build-time generation.

## Dependencies
- Depends on the mode-definition framework recognizing `RESET_FLOAT_FORMAT` and `FRACTIONAL_FLOAT_MODE`.
- Requires Motorola-specific float format descriptors such as `motorola_single_format`, `motorola_double_format`, and `ieee_extended_motorola_format`.

## Integration Points
- Included by GCC’s mode-generation machinery for the M68K target.
- Influences floating-point constant handling, NaN canonicalization, and `XFmode` layout.

## Risks
- Floating-point format changes affect ABI, constant folding expectations, and debug/runtime interoperability.
- The comments call out NaN representation differences explicitly, so mismatches with the rest of the backend or libraries are correctness risks.

## Test/Build Signals
- Signals include successful mode generation and floating-point tests covering single, double, and extended precision constants, NaNs, and calling conventions.
