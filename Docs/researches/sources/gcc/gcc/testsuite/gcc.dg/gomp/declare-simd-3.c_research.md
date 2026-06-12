# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-simd-3.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-simd-3.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `f1`, `f2`. Key directive-level APIs are `#pragma omp declare simd linear(p:1) linear(val(q):-1) linear(s:-3)`, `#pragma omp declare simd linear(p:s) linear(q:t) uniform (s) linear(r:s) notinbranch simdlen(4) uniform(t)`, `#pragma omp declare simd linear(p:s) linear(q:t) uniform (s) linear(r:s) notinbranch simdlen(8) uniform(t)`.

## Control Flow
Control flow is dominated by 3 OpenMP/OpenACC directive site(s). Ordinary loop or block bodies are intentionally simple so that the test isolates scheduling, clause handling, lowering, or dump-generation behavior instead of application logic.

## Dependencies
Compiler configuration is part of the dependency surface: `-Wno-deprecated-openmp`. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself. `dg-final` post-processing is present (15 instance(s)), so success also depends on dump or RTL/tree scan patterns after compilation.

## Risks
OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-Wno-deprecated-openmp`. Expected harness checks include 15 post-pass scan(s).
