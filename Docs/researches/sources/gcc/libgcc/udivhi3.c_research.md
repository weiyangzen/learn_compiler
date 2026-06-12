# Research: sources/gcc/libgcc/udivhi3.c

## Purpose
Defines the 16-bit unsigned division and modulus entry points `__udivhi3` and `__umodhi3` as thin wrappers over the shared core routine `__udivmodhi4`.

## Important APIs/data structures
The exported APIs are `unsigned short __udivhi3 (unsigned short a, unsigned short b)` and `unsigned short __umodhi3 (unsigned short a, unsigned short b)`. The only other interface is the external declaration of `__udivmodhi4(unsigned short num, unsigned short den, int modwanted)`.

## Control flow
Each function is a single call into `__udivmodhi4`, passing `modwanted = 0` for quotient or `modwanted = 1` for remainder, then returning the result unchanged.

## Dependencies
Depends entirely on `__udivmodhi4` for the actual division algorithm and edge-case behavior. There are no local headers or helper macros.

## Integration points
These are standard libgcc runtime symbols used when compiler-generated 16-bit unsigned divide or modulo operations need a callable helper.

## Risks
All semantic risk is delegated to `__udivmodhi4`, including division-by-zero behavior. The wrappers assume the ABI view of `unsigned short` matches the intended HI mode used by the compiler lowering path.

## Test/build signals
The file has no conditional compilation and no local checks, which signals that it is pure ABI glue. Correctness is entirely coupled to the presence and behavior of `__udivmodhi4` at link time.
