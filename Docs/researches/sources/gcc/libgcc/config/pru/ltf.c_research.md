# Research: sources/gcc/libgcc/config/pru/ltf.c

## Purpose
This file implements PRU ABI software-float `float < float`.

## Important APIs/Data Structures
- `CMPtype __pruabi_ltf(SFtype a, SFtype b)`.
- Uses soft-fp `FP_CMP_S`.

## Control Flow
- Unpacks operands, compares them, handles exceptions, and returns `r < 0`.

## Dependencies
- Soft-fp single-precision support and PRU target configuration.

## Integration Points
- Lowered helper for PRU software-float `float` less-than.

## Risks
- Same compare-encoding dependency as the rest of this family.

## Test/Build Signals
- Ordered less-than cases plus NaN behavior are the key runtime signals.
