# Research: sources/gcc/libgcc/config/pru/gtf.c

## Purpose
This file implements PRU ABI software-float `float > float`.

## Important APIs/Data Structures
- `CMPtype __pruabi_gtf(SFtype a, SFtype b)`.
- Soft-fp single-precision compare machinery.

## Control Flow
- Unpacks operands, compares them, handles exceptions, and returns whether the compare code is positive.

## Dependencies
- `<soft-fp/soft-fp.h>`, `<soft-fp/single.h>`, and PRU machine config.

## Integration Points
- Used for PRU `float` greater-than helper calls.

## Risks
- Same compare-code and NaN semantics sensitivity as the other soft-float wrappers.

## Test/Build Signals
- Validate ordered greater-than and NaN behavior.
