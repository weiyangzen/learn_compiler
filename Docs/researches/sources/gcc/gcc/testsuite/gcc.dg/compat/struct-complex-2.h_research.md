# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-complex-2.h

## Purpose
Defines paired struct shapes that represent complex data once with the language complex type and once with an equivalent scalarized struct, enabling ABI comparisons.

## Important APIs/Data Structures
Locally defined aggregate types include `_complex`, `st`, `stc`.

## Control Flow
The header defines equivalent logical payloads in two representations so the runtime test can compare how the ABI treats native complex members versus manually split real/imaginary fields.

## Dependencies
Direct includes: `complex.h`.

## Integration Points
It is a shared helper consumed by sibling files in the `struct-complex` test family, not a standalone executable test. The logical comparison is between native complex members and equivalent scalarized representations, which makes the file useful as an integration point between front-end type lowering and backend calling convention code.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
