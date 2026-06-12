# Research: sources/gcc/libgcc/config/epiphany/udivsi3-float.c

## Purpose
This C fallback in `sources/gcc/libgcc/config/epiphany/udivsi3-float.c` implements a compiler-emitted arithmetic helper for Epiphany using portable operations. It is used where assembly variants are unavailable or where the build selects the C implementation of the same libgcc helper.

## Important APIs/Data Structures
Notable macros/constants: STEP(n).

## Control Flow
The C implementations compute an initial bit-distance estimate, then use a `switch`/fallthrough chain of `STEP(n)` cases to perform repeated subtract-or-skip operations without an explicit loop counter. Signed variants normalize signs before the worker and restore sign on exit; modulo variants reuse the same estimate but return the residual accumulator instead of a quotient.

## Dependencies
The file is largely self-contained and depends mainly on the target assembler/compiler, the libgcc build macros that select it, and the target ABI itself.

## Integration Points
Its main integration point is the target libgcc archive/shared library, where the backend, linker, or startup sequence expects the named symbol or section fragment to exist.

## Risks
Arithmetic helpers must handle divide-by-zero policy, sign restoration, and top-bit overflow cases exactly as the backend expects, or generated code will misbehave on edge inputs.

## Test/Build Signals
There is no local self-test in the file; confidence comes from successful target-specific libgcc builds and whichever GCC runtime tests exercise the exported helper symbol(s).
