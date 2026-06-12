# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-simd-2.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-simd-2.c`. It exercises test parsing of #pragma omp declare simd under `compile` mode.

## Important APIs/Data Structures
Externally declared or prototype-only functions include `fn5`, `fn6`, `fn7`, `fn8`, `fn9`, `fn10`, `fn11`, `f12`, `f13`, `f14`, and 3 more; these act as placeholders for type checking, lowering, or unresolved-link tests rather than as implemented helpers here. Important data-shape coverage comes from structs `D`. Key directive-level APIs are `#pragma omp declare simd`, `#pragma omp declare simd`, `#pragma omp declare simd`, `#pragma omp declare simd linear (a)`, `#pragma omp declare simd`, `#pragma omp declare simd`, `#pragma omp threadprivate(t) /* { dg-error "must be followed by function declaration or definition or another" } */`, `#pragma omp declare simd inbranch notinbranch /* { dg-error "clause is incompatible with" } */` plus 11 more directive instances.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 19 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
The file also depends on external declarations such as `fn5`, `fn6`, `fn7`, `fn8`, `fn9`, `fn10`, `fn11`, `f12`, and 5 more, which are used to make calls, type checks, or pragma clauses meaningful without defining full implementations here. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Expected harness checks include 15 expected error annotation(s).
