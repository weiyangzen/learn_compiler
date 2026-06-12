# Research: sources/gcc/libgcc/udivmod.c

## Purpose
Provides the generic word-sized unsigned division and modulus wrappers `__udivsi3` and `__umodsi3`, both implemented in terms of `__udivmodsi4`.

## Important APIs/data structures
The exported APIs are `long __udivsi3 (long a, long b)` and `long __umodsi3 (long a, long b)`, with an external dependency on `__udivmodsi4(unsigned long num, unsigned long den, int modwanted)`.

## Control flow
Both wrappers are one-liners: call `__udivmodsi4` with either quotient or remainder mode selected by the `modwanted` flag and return what the core routine produces.

## Dependencies
Depends entirely on `__udivmodsi4` for the algorithm. The signed-looking return type `long` is used as the carrier for SI-mode-sized results even though the computation is unsigned.

## Integration points
These symbols are canonical libgcc helpers for compiler-generated unsigned SI-mode division and modulo when direct code generation is not available or not desirable for the target.

## Risks
The ABI contract relies on `long` and `unsigned long` matching the intended SI-mode size in the compilation environment. If the build system were to compile this file in a host/target configuration where that assumption is wrong, the wrappers would expose the wrong width.

## Test/build signals
There is no conditional compilation or local verification in the file. That simplicity is itself a build signal: this source is meant to be width glue around `__udivmodsi4`, not an independent algorithm implementation.
