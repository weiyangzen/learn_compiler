# Research: sources/gcc/libgcc/config/rl78/rl78-mul.h

## Purpose
Provides a macro-based generic shift-add multiplication template for RL78 libgcc instantiations.

## Important APIs/data structures
- Defines `C3(__mul,NAME_MODE,3)` using `UINT_TYPE`, `BITS_MINUS_1`, and `NAME_MODE` provided by the includer.
- The algorithm tracks an accumulator `rv` and iteratively shifts the multiplicand and multiplier.

## Control flow
- Repeatedly tests the low bit of `a`, conditionally adds `b` into the result, then shifts `a` right and `b` left until `a` becomes zero.

## Dependencies
- Depends entirely on preprocessor parameters defined by the including source.

## Integration points
- Used by `lib2mul.c` to instantiate narrow RL78 multiplication helpers.

## Risks
- Template misuse is the main risk; the algorithm itself is straightforward but assumes unsigned shift behavior through `UINT_TYPE`.

## Test/build signals
- Build success depends on the including file supplying coherent type and width macros.
- Runtime validation should compare instantiated helpers against plain C multiply across the full value range for the chosen mode.

