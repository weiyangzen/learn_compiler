# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-os-support.h

## Purpose
Check if the OS supports executing AVX instructions. In practice, `sources/gcc/gcc/testsuite/gcc.target/i386/avx-os-support.h` is an i386 testsuite case centered on os support.

## Important APIs/Data Structures
Local entry points/helpers: avx_os_support.

## Control Flow
Control flow is declarative rather than procedural: the header defines macros, helpers, and gating code that callers invoke from their own `main`, `TEST`, or verification routines.

## Dependencies
Dependencies are limited to the default GCC testsuite harness and standard target option processing.

## Integration Points
Integration point is outward-facing: neighboring AVX runtime tests include this header to share CPUID/OS support checks and vector result comparators.

## Risks
Because this is a shared header, any signature or macro drift can fan out into many AVX runtime tests at once.

## Test/Build Signals
No explicit assembler matcher is present; success is driven by compile/run completion and any in-test `abort`/printf logic.
