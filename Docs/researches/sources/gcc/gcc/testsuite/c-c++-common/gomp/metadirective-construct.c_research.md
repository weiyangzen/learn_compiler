# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/metadirective-construct.c

## Purpose
Validates OpenMP `metadirective` selector parsing, variant selection, and lowering expectations. In this file the main surface area is `target`, `parallel`, `metadirective`, `teams`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Preprocessor helpers: `N`, `S`.
- Defined functions: `init`, `check`, `f1`, `f2`, `f3`, and 7 more.
- OpenMP directive heads exercised: `target`, `parallel`, `metadirective`, `teams`.

## Control Flow
- `init`: contains 1 explicit loop(s).
- `check`: contains 1 explicit loop(s); contains 1 conditional branch(es); calls `abort`.
- `f1`: uses `target`, `parallel`, `metadirective`; contains 1 explicit loop(s); calls `when`, `default`, `at`, `message`.
- `f2`: uses `target`, `parallel`, `metadirective`; contains 1 explicit loop(s); calls `when`, `default`, `at`, `message`.
- `f3`: uses `target`, `parallel`, `metadirective`; contains 1 explicit loop(s); calls `when`, `default`, `at`, `message`.
- After the front end accepts the source, the testsuite also inspects optimized dumps, so success depends on both parsing and later compiler pipeline behavior.

## Dependencies
- Direct includes: <stdlib.h>.
- Harness-supplied build flags: "-foffload=disable -fdump-tree-optimized"; "-Wno-deprecated-openmp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `target`, `parallel`, `metadirective`, `teams`, along with clause parsing and semantic checks attached to those directives.
- `dg-final` expectations tie the file into middle-end or dump-verification stages, not just parser acceptance.
- Files with `main`/`abort` also integrate with the runtime library or simulator path used by Dejagnu execution tests.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.
- Dump-based checks are brittle against optimization pass refactoring because symbol names and fold shapes may change without user-visible regressions.
- Runtime tests can become flaky if vectorization, offloading, or scheduling assumptions change underneath the ordered/parallel semantics being asserted.

## Test/Build Signals
- `dg-do`: compile
- `dg-additional-options`: "-foffload=disable -fdump-tree-optimized"; "-Wno-deprecated-openmp"
- `dg-final`: 1 post-pass scan/check directive(s), typically for optimized dump validation.
