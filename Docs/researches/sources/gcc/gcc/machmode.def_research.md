# Research: sources/gcc/gcc/machmode.def

## Purpose
Defines GCC's machine-mode inventory in a declarative macro language consumed by mode-generation tooling. It is the canonical source for core scalar, complex, fixed-point, decimal-float, and baseline vector-related mode definitions.

## Important APIs/data structures
- Declarative macros such as `RANDOM_MODE`, `BOOL_MODE`, `INT_MODE`, `INT_N`, `FLOAT_MODE`, `CC_MODE`, `FRACT_MODE`, `UFRACT_MODE`, `ACCUM_MODE`, `UACCUM_MODE`, `COMPLEX_MODES`, and `DECIMAL_FLOAT_MODE`.
- Embedded documentation explains constraints on arguments like `CLASS`, `MODE`, `BYTESIZE`, `PRECISION`, and `FORMAT`.

## Control flow
- Not executable at runtime.
- Processed by `genmodes` as an ordered specification: later entries may refer to earlier modes, and generation logic derives tables and enums from these declarations.

## Dependencies
- Depends conceptually on `mode-classes.def`, `machmode.h`, and `genmodes` output.
- References floating-point format objects such as `ieee_single_format` and `decimal_double_format`.

## Integration points
- Supplies the raw data that becomes `NUM_MACHINE_MODES`, mode-name tables, mode-class tables, widening relations, and helper arrays consumed through `machmode.h`.
- Front ends, RTL, and back ends all depend on the generated results indirectly.

## Risks
- Order matters for declarations that reference existing modes.
- Comments explicitly warn that widening storage assumptions in generators and headers would need updates if modes exceeded current byte-size limits.
- Changes here have very wide blast radius because downstream generated tables permeate GCC.

## Test/build signals
- Strongest signal is successful regeneration/compilation of mode tables and headers.
- Behavioral validation comes from the compiler correctly handling scalar and vector type/mode selection after a change.
