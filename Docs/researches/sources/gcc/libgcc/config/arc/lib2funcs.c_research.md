# Research: sources/gcc/libgcc/config/arc/lib2funcs.c

## Purpose
Provides fallback C implementations of selected ARC libgcc helpers when the RF16 configuration is enabled. Specifically, it supplies a generic 64-bit multiply and unsigned 32-bit modulus helper.

## Important APIs/Data Structures
Defines typedefs `sint64_t`, `uint64_t`, `nint32_t`, and `word_t` using GCC machine modes. Exports `__muldi3` and `__umodsi3`, plus internal inline helper `udivmodsi4`.

## Control Flow
`__muldi3` performs shift-and-add multiplication across the bits of the first operand. `udivmodsi4` left-shifts the denominator until aligned with the numerator, then walks back down to build the quotient or remainder, and `__umodsi3` invokes it with `modwanted = 1`.

## Dependencies
This file depends only on GCC mode attributes and the `__ARC_RF16__` build guard. It is a C fallback for functionality otherwise implemented in `lib1funcs.S`.

## Integration Points
It complements `lib1funcs.S` in RF16 builds where some assembly helpers are unavailable or undesirable. The exported symbols must match the same libgcc ABI used by compiler-generated integer arithmetic operations.

## Risks
The helpers are intentionally generic and likely slower than architecture-specific assembly versions. Because they are conditionally compiled only for RF16, they are at risk of receiving less test coverage than the main assembly implementations.

## Test/Build Signals
The `__ARC_RF16__` guard is the key build signal. Tests should validate 64-bit multiply correctness, unsigned modulus edge cases, and divide/mod remainder behavior across small and large numerators/denominators.
