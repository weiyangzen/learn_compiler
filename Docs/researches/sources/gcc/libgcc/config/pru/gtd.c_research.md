# Research: sources/gcc/libgcc/config/pru/gtd.c

## Purpose
This file implements PRU ABI software-float `double > double`.

## Important APIs/Data Structures
- `CMPtype __pruabi_gtd(DFtype a, DFtype b)`.
- Soft-fp compare macro `FP_CMP_D`.

## Control Flow
- Unpacks inputs, computes a compare code, handles pending exceptions, and returns `r > 0`.

## Dependencies
- Soft-fp double support and PRU machine configuration.

## Integration Points
- Library helper for lowered `>` comparisons on doubles.

## Risks
- Depends on compare-result encoding and soft-fp NaN semantics.

## Test/Build Signals
- Greater-than, equality, reversed operands, and NaN cases should be covered.
