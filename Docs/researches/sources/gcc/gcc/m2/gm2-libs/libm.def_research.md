# Research: sources/gcc/gcc/m2/gm2-libs/libm.def

## Purpose
Provides Modula-2 bindings for selected `libm` functions, mainly as a fallback layer behind higher-level math modules that may inline operations.

## Important APIs/Data Structures
Exports trigonometric, inverse trigonometric, exponential, logarithmic, power, root, and rounding functions for `REAL`, `LONGREAL`, and `SHORTREAL` variants, including `exp10*`. There are no local records; the module is a pure foreign interface table.

## Control Flow
No executable logic exists in the definition module. Calls dispatch directly to linked math-library routines.

## Dependencies
Depends on the host math library and on build configuration resolving symbols such as `sin`, `sqrt`, `pow`, and optionally the `exp10*` family.

## Integration Points
The comments explicitly position this module under `MathLib0` and `RealMath`: those higher-level modules prefer inline code and fall back to these bindings when needed.

## Risks
Availability of some functions, especially `exp10*`, is platform-dependent. The file assumes C library symbol names and floating-point widths line up cleanly with gm2 scalar types.

## Test/Build Signals
Linking against `-lm` is the key build signal. Runtime validation should compare representative function results across the three precision families and exercise targets where `exp10` support may differ.
