# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma_run_double_results_1.h

## Purpose
This header is a shared expected-results fixture for nearby x86 tests. It contributes precomputed `TYPE` arrays that runtime drivers include when validating numerical FMA-style outputs.

## Important APIs/Data Structures
- No local function bodies are defined in this file; it works through data declarations, macros, or included templates.
- Preprocessor surface: `fma_run_double_results_1`
- Key data structures: arrays `res_test0000[32]`, `res_test0001[32]`, `res_test0010[32]`, `res_test0011[32]`, `res_test0100[32]`, `res_test0101[32]`, `res_test0110[32]`, `res_test0111[32]`

## Control Flow
This header has no standalone executable flow. It contributes constants, macros, declarations, or helper bodies that companion source files incorporate into their own test drivers.

## Dependencies
- Key macros/config: `fma_run_double_results_1`

## Integration Points
- This file integrates indirectly: companion source files include it, and their DejaGnu directives determine when its contents are compiled or executed.

## Risks
- Because this is a shared header, small macro, type, or data-layout changes can fan out into multiple companion tests at once.

## Test/Build Signals
- Harness mode: no standalone `dg-do`; this file is intended to be included by companion tests.
