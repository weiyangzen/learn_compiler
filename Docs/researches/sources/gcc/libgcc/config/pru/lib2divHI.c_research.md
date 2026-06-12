# Research: sources/gcc/libgcc/config/pru/lib2divHI.c

## Purpose
This file instantiates 16-bit signed and unsigned division/modulo helpers for PRU by parameterizing the shared `pru-divmod.h` algorithm.

## Important APIs/Data Structures
- Mode typedefs for PRU integer widths.
- Configuration macros:
  - `UINT_TYPE uint16_type`
  - `SINT_TYPE sint16_type`
  - `BITS_MINUS_1 15`
  - `NAME_MODE hi`
- The included template emits `udivmodhi4`, `__gnu_divhi3`, `__gnu_modhi3`, `__gnu_udivhi3`, `__gnu_umodhi3` style helpers.

## Control Flow
- No file-local functions; all logic comes from `pru-divmod.h`, which implements shift/subtract restoring division and sign normalization.

## Dependencies
- Depends on `pru-divmod.h` and the type-mode mapping expected by libgcc.

## Integration Points
- Used by PRU builds that need HImode division/modulo libfuncs.

## Risks
- Division-by-zero behavior is whatever the shared template does; this wrapper adds no extra target-specific checks.
- Wrong `BITS_MINUS_1` or mode typedefs would break the algorithm.

## Test/Build Signals
- Key tests are signed and unsigned 16-bit divide/mod edge cases, including negative operands.
