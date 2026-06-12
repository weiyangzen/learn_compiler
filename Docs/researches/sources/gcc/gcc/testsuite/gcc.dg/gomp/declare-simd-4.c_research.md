# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-simd-4.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-simd-4.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Externally declared or prototype-only functions include `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`; these act as placeholders for type checking, lowering, or unresolved-link tests rather than as implemented helpers here. Key directive-level APIs are `#pragma omp declare simd linear(a:1 + b) uniform(b) /* { dg-error ".linear. clause step .b \\+ 1. is neither constant nor a parameter" } */`, `#pragma omp declare simd linear(a:b + 1) uniform(b) /* { dg-error ".linear. clause step .b \\+ 1. is neither constant nor a parameter" } */`, `#pragma omp declare simd linear(a:2 * b) uniform(b) /* { dg-error ".linear. clause step .b \\* 2. is neither constant nor a parameter" } */`, `#pragma omp declare simd linear(a:b) /* { dg-error ".linear. clause step is a parameter .b. not specified in .uniform. clause" } */`, `#pragma omp declare simd linear(a:b) linear(b:1) /* { dg-error ".linear. clause step is a parameter .b. not specified in .uniform. clause" } */`, `#pragma omp declare simd linear(a:5 + 2 * 3)`, `#pragma omp declare simd linear(a:c) /* { dg-error ".linear. clause step .c. is neither constant nor a parameter" } */`, `#pragma omp declare simd linear(a:2 * c + 1) /* { dg-error ".linear. clause step .\[^\n\r]*. is neither constant nor a parameter" } */` plus 1 more directive instances.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 9 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
Compiler configuration is part of the dependency surface: `-fopenmp-simd`. The file also depends on external declarations such as `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, and 1 more, which are used to make calls, type checks, or pragma clauses meaningful without defining full implementations here. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-fopenmp-simd`. Expected harness checks include 8 expected error annotation(s).
