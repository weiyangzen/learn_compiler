# Research: sources/gcc/libgcc/config/msp430/lib2bitcountHI.c

## Purpose
This file instantiates a subset of generic libgcc bit-counting helpers for MSP430 with a 16-bit word assumption. It compensates for the target's unusual `LIBGCC2_UNITS_PER_WORD` needs by generating explicit versions of selected SI-mode routines.

## Important APIs/Data Structures
It does not hand-code the algorithms; instead it selects helpers through macros such as C3B, C3, LIBGCC2_UNITS_PER_WORD, L_clzsi2, L_ctzsi2, L_ffssi2, and 2 more and includes "libgcc2.c". The resulting object contributes `clz`, `ctz`, `ffs`, parity, and popcount routines.

## Control Flow
Local control flow is absent because the real implementations come from `libgcc2.c`. This source only defines the target configuration for that inclusion.

## Dependencies
It depends on `libgcc2.c` and on MSP430 target headers having documented why the extra instantiations are needed.

## Integration Points
The compiler and runtime can call the generated counting helpers when optimizing or lowering builtins that the 16-bit target cannot implement inline efficiently.

## Risks
The risk here is mostly configuration mismatch. If the selected unit size or helper list drifts from the backend's expectations, the archive may miss required symbols or provide incorrectly sized semantics.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
