# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma_run_float_4.c

## Purpose
This file is a DejaGnu run driver for the shared x86 FMA runtime harness. It fixes `TYPE` to `float`, pulls in `"fma_4.h", "fma_run_float_results_4.h", "fma-check.h", "fma_main.h"`, and relies on compiler options `-O3 -Wno-attributes -mfpmath=sse -mfma` so the shared harness can validate float FMA contraction against precomputed outputs.

## Important APIs/data structures
Notable macros or defines: `TYPE`. Included support comes from `"fma_4.h", "fma_run_float_results_4.h", "fma-check.h", "fma_main.h"`.

## Control flow
The file itself has no local functions. It sets `TYPE`, includes one scenario header and one result header, then hands control to shared harness code in `fma-check.h` and `fma_main.h`, which generate the actual test bodies and run the comparisons.

## Dependencies
Source-level dependencies: `"fma_4.h", "fma_run_float_results_4.h", "fma-check.h", "fma_main.h"`. The DejaGnu harness also depends on target gating: `/* { dg-require-effective-target fma } */`.

## Integration points
This file plugs into the shared FMA test stack rather than standing alone: scenario headers define operands, result headers define golden outputs, and common harness headers compile and verify the test matrix. Compiler-option integration is explicit through `-O3 -Wno-attributes -mfpmath=sse -mfma`.

## Risks
Because the file is intentionally minimal, most maintenance risk sits in hidden assumptions: target feature availability, GCC-specific builtins or attributes, and DejaGnu scan patterns that can become stale as the backend evolves.

## Test/build signals
DejaGnu mode: `run`. Build options: `-O3 -Wno-attributes -mfpmath=sse -mfma`. Target gating: `/* { dg-require-effective-target fma } */`. The file relies on its surrounding test harness rather than local scan directives.
