# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/lastprivate-conditional-5.c

## Purpose
Checks where conditional `lastprivate` is accepted or rejected, with emphasis on construct restrictions and scalar-only requirements. In this file the main surface area is `for`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`, `bar`, `baz`.
- OpenMP directive heads exercised: `for`.

## Control Flow
- `foo`: uses `for`; contains 1 explicit loop(s); contains 1 conditional branch(es); calls `lastprivate`.
- `bar`: uses `for`; contains 1 explicit loop(s); contains 1 conditional branch(es); calls `lastprivate`, `schedule`.
- `baz`: uses `for`; contains 1 explicit loop(s); contains 1 conditional branch(es); calls `lastprivate`, `schedule`.
- After the front end accepts the source, the testsuite also inspects optimized dumps, so success depends on both parsing and later compiler pipeline behavior.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-O2 -fopenmp -fdump-tree-ompexp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `for`, along with clause parsing and semantic checks attached to those directives.
- `dg-final` expectations tie the file into middle-end or dump-verification stages, not just parser acceptance.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- Dump-based checks are brittle against optimization pass refactoring because symbol names and fold shapes may change without user-visible regressions.

## Test/Build Signals
- `dg-do`: compile
- `dg-options`: "-O2 -fopenmp -fdump-tree-ompexp"
- `dg-final`: 2 post-pass scan/check directive(s), typically for optimized dump validation.
