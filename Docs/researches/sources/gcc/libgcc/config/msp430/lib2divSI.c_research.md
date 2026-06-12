# Research: sources/gcc/libgcc/config/msp430/lib2divSI.c

## Purpose
This file instantiates the generic MSP430 divide and modulo template for `SI` mode operands. This file also carries ABI-compatibility aliases and a stub for historical misspellings of the MSP430 long-division entry points.

## Important APIs/Data Structures
It defines the parameterization macros C3B, C3, UINT_TYPE, SINT_TYPE, BITS_MINUS_1, NAME_MODE and then includes "msp430-divmod.h". The generated surface includes signed divide and modulo, unsigned divide and modulo, and the shared `udivmod` worker for the chosen width.

## Control Flow
The real algorithm lives in `msp430-divmod.h`: it left-shifts the denominator until aligned with the numerator, then walks back down accumulating quotient bits and optionally returning the remainder. Signed helpers normalize operand signs before calling the unsigned core and reapply the sign afterward.

## Dependencies
It depends on the type aliases and width macros in this file plus the shared implementation from `msp430-divmod.h`.

## Integration Points
The compiler uses these helpers when it lowers divide and modulo operations that are too wide for native MSP430 instructions.

## Risks
Template-generated arithmetic is compact, but subtle off-by-one errors or wrong sign normalization would affect every generated helper for the mode. The SI variant also has compatibility symbol baggage that must not regress.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
