# Research: sources/gcc/gcc/testsuite/gcc.target/i386/f16c-check.h

## Purpose
This header is shared test infrastructure for the i386 testsuite. It centralizes helper functions, macros, or entry-point scaffolding so multiple companion test files can exercise the same target feature without duplicating logic.

## Important APIs/Data Structures
- Functions defined: `main`
- Included files: `stdlib.h`, `stdio.h`, `cpuid.h`, `m256-check.h`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `__get_cpuid`, `f16c_test`, `printf` before returning success or triggering a failure path.

## Dependencies
- Headers/templates: `stdlib.h`, `stdio.h`, `cpuid.h`, `m256-check.h`

## Integration Points
- This file integrates indirectly: companion source files include it, and their DejaGnu directives determine when its contents are compiled or executed.
- CPU-feature discovery paths tie the test to target feature tables and the libgcc/runtime view of x86 capabilities.

## Risks
- Because this is a shared header, small macro, type, or data-layout changes can fan out into multiple companion tests at once.

## Test/Build Signals
- Harness mode: no standalone `dg-do`; this file is intended to be included by companion tests.
