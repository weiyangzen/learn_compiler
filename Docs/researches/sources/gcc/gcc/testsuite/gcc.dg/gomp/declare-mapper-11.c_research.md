# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-mapper-11.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/declare-mapper-11.c`. It exercises error-checking tests for "omp declare mapper". under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `main`. Important data-shape coverage comes from structs `or`; unions `type`; typedefs `ptr`, `z`. Key directive-level APIs are `#pragma omp declare mapper (S v) map(v.size, v.ptr[:v.size])`, `#pragma omp declare mapper (default: S v) map (to: v.size) map (v)`, `#pragma omp declare mapper (case: S v) map (to: v.size)`, `#pragma omp declare mapper (name:Z [5]foo) map (foo[0].z)`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 4 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Expected harness checks include 3 expected error annotation(s).
