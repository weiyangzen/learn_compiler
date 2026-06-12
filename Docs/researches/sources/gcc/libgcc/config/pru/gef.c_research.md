# Research: sources/gcc/libgcc/config/pru/gef.c

## Purpose
This file implements PRU ABI software-float `float >= float`.

## Important APIs/Data Structures
- `CMPtype __pruabi_gef(SFtype a, SFtype b)`.
- Uses `FP_CMP_S(r, A, B, -2, 2)`.

## Control Flow
- Unpacks single-precision operands, compares them, handles exceptions, and returns `r >= 0`.

## Dependencies
- Soft-fp single-precision headers and PRU `sfp-machine.h`.

## Integration Points
- Used for PRU soft-float `>=` on `float`.

## Risks
- Shares the compare-result encoding dependency of the double variant.

## Test/Build Signals
- Verify ordered compares and NaN behavior for `float`.
