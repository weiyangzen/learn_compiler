# Research: sources/gcc/libgcc/config/epiphany/ieee-754/uneqsf2.S

## Purpose
This Epiphany IEEE-754 helper in `sources/gcc/libgcc/config/epiphany/ieee-754/uneqsf2.S` implements one specific floating-point runtime primitive in assembly. It exists because the target needs predictable bit-level behavior for comparison or reciprocal/division support without relying on a full hardware floating-point implementation.

## Important APIs/Data Structures
Assembly/global entry points: SYM(__uneqsf2).

## Control Flow
These comparison helpers are short branchy assembly routines. They inspect operand sign/exponent/fraction encodings, reject unordered NaN cases where required, and return the ABI comparison result directly from the chosen branch path.

## Dependencies
Direct includes: #include "../epiphany-asm.h". Depends on `epiphany-asm.h` for symbol decoration, temp-register names, and section/type annotations.

## Integration Points
Its main integration point is the target libgcc archive/shared library, where the backend, linker, or startup sequence expects the named symbol or section fragment to exist.

## Risks
Handwritten assembly is tightly coupled to calling convention, register allocation rules, and instruction semantics; silent ABI drift would break it badly.

## Test/Build Signals
There is no local self-test in the file; confidence comes from successful target-specific libgcc builds and whichever GCC runtime tests exercise the exported helper symbol(s).
