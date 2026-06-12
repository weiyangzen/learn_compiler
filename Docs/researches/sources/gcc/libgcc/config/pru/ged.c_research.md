# Research: sources/gcc/libgcc/config/pru/ged.c

## Purpose
This file implements PRU ABI software-float `double >= double`.

## Important APIs/Data Structures
- `CMPtype __pruabi_ged(DFtype a, DFtype b)`.
- Uses `FP_CMP_D(r, A, B, -2, 2)` to get an ordered/unordered-aware compare result.

## Control Flow
- Unpacks both doubles, performs a generic compare, handles exceptions, and returns `r >= 0`.

## Dependencies
- Depends on soft-fp double support and the PRU machine header.

## Integration Points
- Used for lowered `>=` comparisons on PRU soft-float doubles.

## Risks
- Correctness depends on the meaning of the compare-result encoding produced by `FP_CMP_D`.

## Test/Build Signals
- Check ordered comparisons, NaN behavior, and exception generation.
