# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-mapper-13.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-mapper-13.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Important data-shape coverage comes from structs `S`, `V`. Key directive-level APIs are `#pragma omp declare mapper (bar: struct S s: s) map(s) /* { dg-error "'#pragma omp declare mapper' not at file or block scope" } */`, `#pragma omp declare mapper (struct V z : z) map(z) /* { dg-error "'#pragma omp declare mapper' not at file or block scope" } */`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 2 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Expected harness checks include 4 expected error annotation(s).
