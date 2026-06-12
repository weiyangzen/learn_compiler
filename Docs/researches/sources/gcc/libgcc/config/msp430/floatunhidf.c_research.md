# Research: sources/gcc/libgcc/config/msp430/floatunhidf.c

## Purpose
This public-domain wrapper exposes `__floatunhidf` for MSP430 by widening a smaller integer input and delegating to `__floatunsidf`. It exists so the target gets explicit unsigned halfword-to-floating conversion entry points without duplicating the wider conversion logic.

## Important APIs/Data Structures
The public API is `__floatunhidf` and the important dependency is the external helper `__floatunsidf`. There are no complex data structures; the function just casts the input to the expected wider integer type.

## Control Flow
The wrapper is a single straight-line call. It widens the argument, calls the existing SI-mode conversion helper, and returns that result.

## Dependencies
The file depends on `__floatunsidf` being provided elsewhere in libgcc and on the target ABI agreeing on the promoted integer and floating-point calling conventions.

## Integration Points
Compiler-generated conversion sequences can call this thin wrapper instead of emitting a separate target-specific conversion body.

## Risks
The code is simple, but all semantics are inherited from the delegated SI-mode helper. If the cast type is wrong, sign extension or zero extension errors would silently propagate.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
