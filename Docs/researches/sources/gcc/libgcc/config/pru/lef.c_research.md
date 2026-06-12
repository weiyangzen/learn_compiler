# Research: sources/gcc/libgcc/config/pru/lef.c

## Purpose
This file implements PRU ABI software-float `float <= float`.

## Important APIs/Data Structures
- `CMPtype __pruabi_lef(SFtype a, SFtype b)`.
- Uses `FP_CMP_S(r, A, B, 2, 2)`.

## Control Flow
- Unpacks single-precision operands, compares them, handles exceptions, and returns `r <= 0`.

## Dependencies
- Soft-fp single support and PRU target configuration.

## Integration Points
- Used by PRU-generated software-float `<=` comparisons on `float`.

## Risks
- Same compare-encoding dependency as related wrappers.

## Test/Build Signals
- Ordered comparisons and NaN behavior are the key runtime signals.
