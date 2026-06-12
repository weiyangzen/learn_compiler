# Research: sources/gcc/libgcc/config/msp430/mpy.c

## Purpose
This public-domain file provides a simple signed 16-bit software multiply helper for MSP430. It is the fallback algorithmic implementation when the hardware multiplier path is not in use.

## Important APIs/Data Structures
The single exported routine is __mulhi3. It uses a signedness flag, a running accumulator, and a bit counter rather than any target-specific data structure.

## Control Flow
The function normalizes the sign by negating a negative multiplier, then runs a classic shift-add loop over the multiplier bits. If the result should be negative, it negates the final accumulator before returning.

## Dependencies
There are no external dependencies. The helper relies only on standard integer operations.

## Integration Points
It provides `__mulhi3`, which generated code or other runtime routines can call for halfword multiplication.

## Risks
The algorithm is intentionally minimal, so it trades speed for portability. Its correctness hinges on the sign-normalization path and on avoiding accidental promotion surprises in the loop.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
