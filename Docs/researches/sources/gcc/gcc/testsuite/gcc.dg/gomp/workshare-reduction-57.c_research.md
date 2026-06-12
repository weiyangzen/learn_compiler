# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/workshare-reduction-57.c

## Purpose
This file validates OpenMP lowering for `parallel` by compiling with dump options and scanning GCC output. The source is intentionally small, but its clause mix and loop shape are arranged to force a stable set of `GOMP` builtins or optimized dump markers.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-O2 -fopenmp -fdump-tree-optimized". `dg-additional-options` appears 1 time(s): dg-additional-options "-Wno-deprecated-openmp". `dg-final` appears 7 time(s): dg-final { scan-tree-dump-times "__builtin_GOMP_loop_ull_doacross_start \[^\n\r]*, (?:2147483650|-2147483646), 1, " 1 "optimized"; dg-final { scan-tree-dump-times "__builtin_GOMP_loop_end " 1 "optimized"; dg-final { scan-tree-dump-times "__builtin_GOMP_doacross_ull_post " 1 "optimized"; plus 4 more.
- OpenMP or transform trigger syntax: `#pragma omp parallel`; `#pragma omp for ordered(1) reduction (task, *: j) schedule (dynamic)`; `#pragma omp ordered depend(sink: i - 1)`; `#pragma omp ordered depend(source)`.
- Defined functions: `foo`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `unsigned long long int j;`; `void bar (unsigned long long int *);`.
- Lowering markers referenced in dump scans: `__builtin_GOMP_doacross_ull_post`; `__builtin_GOMP_doacross_ull_wait`; `__builtin_GOMP_loop_end`; `__builtin_GOMP_loop_ull_doacross_start`; `__builtin_GOMP_loop_ull_dynamic_next`; `__builtin_GOMP_parallel`; plus 1 more.

## Control Flow
1. `foo` is a carrier for 1 `for` loop(s). The body carries `#pragma omp parallel`; `#pragma omp for ordered(1) reduction (task, *: j) schedule (dynamic)`; `#pragma omp ordered depend(sink: i - 1)`. It calls `bar`.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Dump scans reference lowering symbols like `__builtin_GOMP_doacross_ull_post`; `__builtin_GOMP_doacross_ull_wait`; `__builtin_GOMP_loop_end`; `__builtin_GOMP_loop_ull_doacross_start`; `__builtin_GOMP_loop_ull_dynamic_next`; `__builtin_GOMP_parallel`, tying the test to GCC's internal runtime interface and dump naming conventions.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Dump-scan variants are brittle against optimizer renaming or equivalent lowering changes because they assert on textual IR markers rather than on semantic equivalence.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-options "-O2 -fopenmp -fdump-tree-optimized"; dg-additional-options "-Wno-deprecated-openmp".
- Post-compilation validation uses 7 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
- Referenced lowering symbols include `__builtin_GOMP_doacross_ull_post`; `__builtin_GOMP_doacross_ull_wait`; `__builtin_GOMP_loop_end`; `__builtin_GOMP_loop_ull_doacross_start`; `__builtin_GOMP_loop_ull_dynamic_next`; `__builtin_GOMP_parallel`, confirming that the test watches a specific compiler-to-runtime interface rather than only final codegen output.
