# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/dispatch-11.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite tests the OpenMP `dispatch` construct, including variant selection, device-pointer rewriting, and clause validation. It uses `dispatch-11.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `declare`, `dispatch`. Local helper/API symbols: `dupl`, `test`, `repl1`, `base1`, `repl2`, `base2`, `repl3`, `base3`. Important types or type aliases: `omp_interop_t`. Preprocessor selectors and constants: `__GOMP_UINTPTR_T_ENUM`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump-times "#pragma omp dispatch interop\\(obj1\\)\[\\n\\r\]" 1 "ori`, `{ scan-tree-dump-times "#pragma omp dispatch device\\(42\\) interop\\(obj1\\) in`, `{ scan-tree-dump-times "#pragma omp dispatch device\\(0\\) interop\\(obj1\\) int`, and 4 more.

## Control Flow
Execution is driven through `dupl`, `test` with OpenMP clauses attached directly to the key statements. The interesting control flow is not algorithmic work but whether the compiler accepts the clause grammar, binds names to the right loop/task context, and, when dump checks exist, lowers the construct to the expected internal representation.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fdump-tree-original"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps. Variant-oriented files link front-end trait parsing with later call resolution and, in dispatch cases, device-pointer or interop argument rewriting.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct. Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Variant resolution is selector-heavy, so new traits or scoring changes can silently redirect calls unless these tests remain precise.

## Test/Build Signals
The file encodes 12 expected `dg-error` diagnostics. Related diagnostics are tied together with 6 `dg-note` anchors. `dg-final` scans contribute 7 post-compile validation points. Build flags of interest: `"-fdump-tree-original"`.
