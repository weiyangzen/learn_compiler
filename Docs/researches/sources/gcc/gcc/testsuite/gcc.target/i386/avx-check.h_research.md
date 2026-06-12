# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-check.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-check.h` is a shared AVX testsuite helper header that centralizes runtime gating, vector unions, and comparison helpers used by neighboring i386 AVX tests.

## Important APIs/Data Structures
Local entry points/helpers: __attribute__, main. Direct GCC builtin usage: __builtin_cpu_supports.

## Control Flow
Control flow is declarative rather than procedural: the header defines macros, helpers, and gating code that callers invoke from their own `main`, `TEST`, or verification routines.

## Dependencies
Includes: <stdlib.h>, "cpuid.h", "m256-check.h", "avx-os-support.h". Attributes affecting code generation: noinline.

## Integration Points
Integration point is outward-facing: neighboring AVX runtime tests include this header to share CPUID/OS support checks and vector result comparators. The file composes with sibling tests or helpers via textual inclusion of cpuid.h, m256-check.h, avx-os-support.h. It plugs into the GCC DejaGnu harness through a conventional test entry point that either runs directly or is wrapped by target-gating helper code.

## Risks
Textual inclusion couples this file to helper implementation details, so refactors in the included source can change behavior without editing the wrapper. Because this is a shared header, any signature or macro drift can fan out into many AVX runtime tests at once.

## Test/Build Signals
No explicit assembler matcher is present; success is driven by compile/run completion and any in-test `abort`/printf logic.
