# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma_run_double_6.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses runtime checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- No local function bodies are defined in this file; it works through data declarations, macros, or included templates.
- Preprocessor surface: `TYPE`
- Included files: `fma_6.h`, `fma_run_double_results_6.h`, `fma-check.h`, `fma_main.h`

## Control Flow
Local control flow is minimal or absent. The test primarily relies on declarations, global data, macros, and compiler side effects rather than an explicit in-file execution path.

## Dependencies
- Headers/templates: `fma_6.h`, `fma_run_double_results_6.h`, `fma-check.h`, `fma_main.h`
- Compiler options: `-O3 -Wno-attributes -mfpmath=sse -mfma`
- Target gating: `/* { dg-require-effective-target fma } */`
- Key macros/config: `TYPE`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.

## Risks
- Runtime outcomes may depend on host CPU feature availability, library behavior, or floating-point environment details when the test is executed natively.

## Test/Build Signals
- Harness mode: `run`
- Primary options: `-O3 -Wno-attributes -mfpmath=sse -mfma`
- Effective-target requirements: `/* { dg-require-effective-target fma } */`
