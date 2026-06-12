# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-1.c

## Purpose
The file is a focused GCC testsuite case for OpenACC `kernels` construct lowering and analysis. It centers on pragmas such as `#pragma acc kernels /* { dg-message "optimized: assigned OpenACC seq loop parallelism" } */`, `#pragma acc kernels /* { dg-message "optimized: assigned OpenACC seq loop parallelism" } */`, `#pragma acc kernels /* { dg-message "optimized: assigned OpenACC seq loop parallelism" } */`, `#pragma acc kernels /* { dg-message "optimized: assigned OpenACC seq loop parallelism" } */` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `kernels`, `loop`; Notable clauses: `seq`; Entry points/helpers: `kernels_empty`, `kernels_eternal`, `kernels_noreturn`, `kernels_loop_ptr_it`.

## Control Flow
Defines 4 functions (`kernels_empty`, `kernels_eternal`, `kernels_noreturn`, `kernels_loop_ptr_it`). Exercises OpenACC constructs `kernels` x4, `loop` x1. Control skeleton contains 1 `for` loop, 1 `while` loop.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Requests compiler options such as `-fopt-info-optimized-omp`; Touches C runtime helpers `abort`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage.

## Risks
Parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
Extra compile flags: `-fopt-info-optimized-omp`.
