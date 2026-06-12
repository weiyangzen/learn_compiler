# Research: sources/gcc/libgcc/config/nds32/lib1asmsrc-newlib.S

## Purpose
This file provides a smaller newlib-oriented NDS32 assembly runtime for basic signed and unsigned 32-bit division and modulo operations used by libgcc.

## Important APIs/Data Structures
The exported routines are `__divsi3`, `__modsi3`, `__udivsi3`, and `__umodsi3`. There are no C data structures; the implementation is register-only and uses local labels to share the same restoring division pattern across the four entry points.

## Control Flow
The signed variants first record the sign, negate negative operands, and then enter the unsigned division core. The core left-shifts the divisor and a bit mask until the divisor is aligned with the dividend, then iteratively subtracts and accumulates quotient bits while shifting both back down. `__divsi3` returns the quotient, `__modsi3` preserves the remainder in `r0`, and the unsigned variants skip the sign-fixup branches.

## Dependencies
The code depends only on the NDS32 assembler and ABI. It does not call out to helper routines or libc, which fits the newlib/libgcc bootstrap use case.

## Integration Points
These symbols satisfy GCC-generated calls when NDS32 code needs software 32-bit divide or modulo support. Because the file is split by `L_*` guards, libgcc can pull in only the required routine bodies for a given build.

## Risks
There is no explicit divide-by-zero trap path; the implementation falls through with a zero result or unchanged remainder semantics driven by the assembly logic, so behavior must match the surrounding libgcc contract. The code is also sensitive to signed negation of `INT_MIN`, where two's-complement wrap behavior is relied upon.

## Test/Build Signals
Build success means each guarded symbol assembles and links cleanly. Runtime confidence comes from quotient/remainder checks for positive and negative operands, `INT_MIN` cases, and division by powers of two and off-by-one divisors.
