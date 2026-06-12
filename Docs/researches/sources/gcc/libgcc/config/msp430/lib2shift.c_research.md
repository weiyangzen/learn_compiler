# Research: sources/gcc/libgcc/config/msp430/lib2shift.c

## Purpose
This source provides C implementations of MSP430 32-bit shift helpers and the halfword `clrsb` wrapper. They are used when the target cannot perform the operation efficiently inline.

## Important APIs/Data Structures
The exported routines are __ashlsi3, __ashrsi3, __clrsbhi2. The small `dd` union lets the code view a 32-bit value as two 16-bit halves while preserving exact bit movement across the word boundary.

## Control Flow
`__ashlsi3` and `__ashrsi3` check for out-of-range shift counts, split the input into 16-bit halves, optionally fast-forward by 16 bits, and then shift one bit at a time while carrying between halves. `__clrsbhi2` delegates to `__clrsbsi2` after sign-extending the halfword.

## Dependencies
The code depends on MSP430 integer mode typedefs and on an external `__clrsbsi2` implementation for the halfword wrapper.

## Integration Points
These helpers satisfy backend-emitted calls for multiword shifts and sign-bit counting on the 16-bit MSP430 architecture.

## Risks
The bit-by-bit loops are straightforward but slow, so they tend to exist because correctness matters more than speed. Any off-by-one in the carry path would only show up for boundary counts and mixed high/low-word patterns.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
