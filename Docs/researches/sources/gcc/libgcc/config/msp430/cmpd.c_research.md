# Research: sources/gcc/libgcc/config/msp430/cmpd.c

## Purpose
This public-domain source provides the MSP430 EABI floating-point comparison entry points for `float` and `double`. It turns ordinary relational comparisons into the ABI-required tri-state return values.

## Important APIs/Data Structures
The two exported routines are __mspabi_cmpf, __mspabi_cmpd. Both return `-1`, `0`, or `1` rather than a boolean.

## Control Flow
Each helper is a simple ordered comparison chain: return `-1` for less-than, `1` for greater-than, and `0` otherwise. There is no special NaN handling in the source itself; the C comparison operators determine the semantics.

## Dependencies
The file does not include headers or call other helpers. It relies on the compiler lowering floating-point comparisons correctly for the target.

## Integration Points
These entry points satisfy MSP430 ABI calls from generated code or runtime libraries that expect the standard compare-helper naming.

## Risks
Because the source is so small, the main semantic question is how NaNs are treated by the compiler's comparison lowering. That behavior is implicit rather than documented here.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
