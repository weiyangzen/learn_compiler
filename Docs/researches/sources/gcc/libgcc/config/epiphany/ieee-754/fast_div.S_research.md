# Research: sources/gcc/libgcc/config/epiphany/ieee-754/fast_div.S

## Purpose
This Epiphany IEEE-754 helper in `sources/gcc/libgcc/config/epiphany/ieee-754/fast_div.S` implements one specific floating-point runtime primitive in assembly. It exists because the target needs predictable bit-level behavior for comparison or reciprocal/division support without relying on a full hardware floating-point implementation.

## Important APIs/Data Structures
Assembly/global entry points: SYM(__fast_recipsf2). Notable macros/constants: P0L, P0H, P1L, P1H.

## Control Flow
These helpers are structured as short setup code followed by a jump into a computed-position step sequence. The setup computes sign handling and/or a rough quotient-bit estimate from float exponent tricks, then execution falls into repeated subtract/shift steps, and the epilogue combines the accumulated first-bit state with the remaining step-derived bits before restoring sign if needed.

## Dependencies
Direct includes: #include "../epiphany-asm.h". Depends on `epiphany-asm.h` for symbol decoration, temp-register names, and section/type annotations.

## Integration Points
Its main integration point is the target libgcc archive/shared library, where the backend, linker, or startup sequence expects the named symbol or section fragment to exist.

## Risks
Handwritten assembly is tightly coupled to calling convention, register allocation rules, and instruction semantics; silent ABI drift would break it badly. Arithmetic helpers must handle divide-by-zero policy, sign restoration, and top-bit overflow cases exactly as the backend expects, or generated code will misbehave on edge inputs.

## Test/Build Signals
There is no local self-test in the file; confidence comes from successful target-specific libgcc builds and whichever GCC runtime tests exercise the exported helper symbol(s).
