# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/metadirective-4.c

## Purpose
Validates OpenMP `metadirective` selector parsing, variant selection, and lowering expectations. In this file the main surface area is `declare`, `metadirective`, `end`, `target`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Preprocessor helpers: `N`.
- Defined functions: `main`.
- OpenMP directive heads exercised: `declare`, `metadirective`, `end`, `target`.

## Control Flow
- `main`: uses `target`; calls `map`, `f`.
- After the front end accepts the source, the testsuite also inspects optimized dumps, so success depends on both parsing and later compiler pipeline behavior.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-fdump-tree-original"; "-fdump-tree-gimple"; "-Wno-deprecated-openmp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `declare`, `metadirective`, `end`, `target`, along with clause parsing and semantic checks attached to those directives.
- `dg-final` expectations tie the file into middle-end or dump-verification stages, not just parser acceptance.
- Files with `main`/`abort` also integrate with the runtime library or simulator path used by Dejagnu execution tests.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.
- Dump-based checks are brittle against optimization pass refactoring because symbol names and fold shapes may change without user-visible regressions.

## Test/Build Signals
- `dg-do`: compile
- `dg-additional-options`: "-fdump-tree-original"; "-fdump-tree-gimple"; "-Wno-deprecated-openmp"
- `dg-final`: 5 post-pass scan/check directive(s), typically for optimized dump validation.
