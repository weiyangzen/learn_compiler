# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/popcount-template.h

## Purpose
- This header is a code-generation template rather than a standalone test body. It defines macros that stamp out multiple popcount loop variants across signed and unsigned integer widths.

## Important APIs/Data Structures
- The central API under test is `__builtin_popcount`.

## Control Flow
- Macro expansion is the whole control flow: `TEST_ALL()` expands into eight `vpopcount_<type>` functions, and each generated function is a single counted loop that assigns `dst[i] = __builtin_popcount(a[i])`.

## Dependencies
- Direct include dependencies: `stdint-gcc.h`.

## Integration Points
- This header integrates by inclusion into `popcount-3.c`, where the generated functions become the concrete bodies scanned for repeated `vcpop.v` emission.

## Risks
- These tests are tightly coupled to successful auto-vectorization. Small changes in loop form, target feature gating, or dump wording can break the checks without changing popcount semantics.

## Test/Build Signals
- This header has no standalone build signal; its evidence comes from whichever including translation unit is compiled and scanned.
