# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/dispatch-5.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite tests the OpenMP `dispatch` construct, including variant selection, device-pointer rewriting, and clause validation. It uses `dispatch-5.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `dispatch`. Local helper/API symbols: `test`, `f1`, `f2`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump "#pragma omp dispatch\[ \t\n\r\{]*int (D\.\[0-9]+);\[ \t\n\r]*v`, `{ scan-tree-dump-times "#pragma omp dispatch is_device_ptr\\(p\\)\[ \t\n\r\{]*in`, `{ scan-tree-dump-times "#pragma omp dispatch is_device_ptr\\(arr\\)\[ \t\n\r\{]*`, and 1 more.

## Control Flow
Execution is driven through `test` with OpenMP clauses attached directly to the key statements. The interesting control flow is not algorithmic work but whether the compiler accepts the clause grammar, binds names to the right loop/task context, and, when dump checks exist, lowers the construct to the expected internal representation.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fdump-tree-gimple"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps. Variant-oriented files link front-end trait parsing with later call resolution and, in dispatch cases, device-pointer or interop argument rewriting.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Variant resolution is selector-heavy, so new traits or scoring changes can silently redirect calls unless these tests remain precise.

## Test/Build Signals
`dg-do` directives request `compile`. `dg-final` scans contribute 4 post-compile validation points. Build flags of interest: `"-fdump-tree-gimple"`.
