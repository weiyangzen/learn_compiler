# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma_main.h

## Purpose
This header is a shared expected-results fixture for nearby x86 tests. It contributes precomputed `TYPE` arrays that runtime drivers include when validating numerical FMA-style outputs.

## Important APIs/Data Structures
- Functions defined: `compare_result`, `fma_test`
- Preprocessor surface: `fma_main`
- Key data structures: arrays `m1[32]`, `m2[32]`, `m3[32]`, `m4[32]`
- Included files: `stdio.h`

## Control Flow
The translation unit defines multiple small helpers `compare_result`, `fma_test`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Headers/templates: `stdio.h`
- Key macros/config: `fma_main`

## Integration Points
- This file integrates indirectly: companion source files include it, and their DejaGnu directives determine when its contents are compiled or executed.

## Risks
- Because this is a shared header, small macro, type, or data-layout changes can fan out into multiple companion tests at once.

## Test/Build Signals
- Harness mode: no standalone `dg-do`; this file is intended to be included by companion tests.
