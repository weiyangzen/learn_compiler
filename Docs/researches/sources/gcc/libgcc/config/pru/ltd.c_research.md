# Research: sources/gcc/libgcc/config/pru/ltd.c

## Purpose
This file implements PRU ABI software-float `double < double`.

## Important APIs/Data Structures
- `CMPtype __pruabi_ltd(DFtype a, DFtype b)`.
- Uses soft-fp `FP_CMP_D`.

## Control Flow
- Unpacks both doubles, performs a compare with the requested unordered policy, handles exceptions, and returns `r < 0`.

## Dependencies
- Soft-fp double headers and PRU machine configuration.

## Integration Points
- Used by PRU soft-float less-than comparisons on `double`.

## Risks
- Compare-result encoding and NaN semantics must stay aligned with GCC.

## Test/Build Signals
- Less-than, equality, greater-than, and NaN cases are the relevant checks.
