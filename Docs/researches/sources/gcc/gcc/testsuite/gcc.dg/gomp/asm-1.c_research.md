# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/asm-1.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/asm-1.c`. It exercises pR middle-end/30263 under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `foo`, `firstprivate`. Externally declared or prototype-only functions include `omp_get_thread_num`, `asm`; these act as placeholders for type checking, lowering, or unresolved-link tests rather than as implemented helpers here. Key directive-level APIs are `#pragma omp parallel shared (s0, s1, s2) private (p0, p1, p2) \`. Language-extension surfaces explicitly exercised here include `asm`.

## Control Flow
Control flow is dominated by 1 OpenMP/OpenACC directive site(s). Ordinary loop or block bodies are intentionally simple so that the test isolates scheduling, clause handling, lowering, or dump-generation behavior instead of application logic.

## Dependencies
Compiler configuration is part of the dependency surface: `-O2 -fopenmp`. The file also depends on external declarations such as `omp_get_thread_num`, `asm`, which are used to make calls, type checks, or pragma clauses meaningful without defining full implementations here. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-O2 -fopenmp`. The file relies mainly on successful compilation/execution under the specified options, with no extra line-local diagnostics beyond the source semantics.
