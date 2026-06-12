# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/metadirective-7.c

## Purpose
Validates OpenMP `metadirective` selector parsing, variant selection, and lowering expectations. In this file the main surface area is `metadirective`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Preprocessor helpers: `N`.
- Defined functions: `f`.
- OpenMP directive heads exercised: `metadirective`.

## Control Flow
- `f`: uses `metadirective`; contains 2 explicit loop(s); calls `when`, `device_num`, `kind`, `arch`, `map`, and 1 more.
- After the front end accepts the source, the testsuite also inspects optimized dumps, so success depends on both parsing and later compiler pipeline behavior.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-fdump-tree-gimple -fdump-tree-ompdevlow".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `metadirective`, along with clause parsing and semantic checks attached to those directives.
- `dg-final` expectations tie the file into middle-end or dump-verification stages, not just parser acceptance.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- Dump-based checks are brittle against optimization pass refactoring because symbol names and fold shapes may change without user-visible regressions.

## Test/Build Signals
- `dg-do`: compile
- `dg-additional-options`: "-fdump-tree-gimple -fdump-tree-ompdevlow"
- `dg-final`: 5 post-pass scan/check directive(s), typically for optimized dump validation.
