# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/dispatch-12.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite tests the OpenMP `dispatch` construct, including variant selection, device-pointer rewriting, and clause validation. It uses `dispatch-12.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `dispatch`. Local helper/API symbols: `test`, `repl1`, `base1`. Important types or type aliases: `omp_interop_t`. Preprocessor selectors and constants: `__GOMP_UINTPTR_T_ENUM`.

## Control Flow
Execution is driven through `test` with OpenMP clauses attached directly to the key statements. The interesting control flow is not algorithmic work but whether the compiler accepts the clause grammar, binds names to the right loop/task context, and, when dump checks exist, lowers the construct to the expected internal representation.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps. Variant-oriented files link front-end trait parsing with later call resolution and, in dispatch cases, device-pointer or interop argument rewriting.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct. Variant resolution is selector-heavy, so new traits or scoring changes can silently redirect calls unless these tests remain precise.

## Test/Build Signals
The file encodes 14 expected `dg-error` diagnostics.
