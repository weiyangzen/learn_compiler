# Research: sources/gcc/gcc/testsuite/gcc.dg/goacc/nested-function-2.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/goacc/nested-function-2.c`. It exercises exercise nested function decomposition, gcc/tree-nested.c. under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `main`, `simple`, `collapse`, `reduction`. Key directive-level APIs are `#pragma acc parallel`, `#pragma acc loop /* { dg-line l_loop[incr c_loop] } */`, `#pragma acc parallel`, `#pragma acc loop collapse (3) /* { dg-line l_loop[incr c_loop] } */`, `#pragma acc parallel reduction (+:j)`, `#pragma acc loop reduction (+:j) collapse (3) /* { dg-line l_loop[incr c_loop] } */`.

## Control Flow
Control flow is dominated by 6 OpenMP/OpenACC directive site(s). Ordinary loop or block bodies are intentionally simple so that the test isolates scheduling, clause handling, lowering, or dump-generation behavior instead of application logic.

## Dependencies
Compiler configuration is part of the dependency surface: `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`. At harness level it depends on GCC OpenACC support, the DejaGnu driver, and frequently optimizer or dump passes whose textual output is scanned for expected builtins, maps, or loop markers.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenACC cases are sensitive to optimization level, builtin expansion timing, and target-dependent lowering decisions that may vary across configurations.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-fopt-info-all-omp`, `--param=openacc-privatization=noisy`. Expected harness checks include 1 expected message annotation(s).
