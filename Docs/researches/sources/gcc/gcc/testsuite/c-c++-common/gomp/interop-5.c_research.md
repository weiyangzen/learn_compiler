# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/interop-5.c

## Purpose
Validates OpenMP `interop` parsing and semantic checks, especially handle typing, modifiers, and `prefer_type` selector handling. In this file the main surface area is `interop`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Enum types: `omp_interop_t`, `omp_interop_fr_t`.
- Defined functions: `f`, `g`.
- OpenMP/runtime APIs mentioned: `omp_lib`, `omp_interop_t`, `omp_interop_none`, `omp_interop_fr_t`, `omp_ifr_cuda`, and 7 more.
- OpenMP directive heads exercised: `interop`.

## Control Flow
- `f`: uses `interop`; calls `init`, `use`, `destroy`, `depend`, `prefer_type`, and 2 more.
- `g`: calls `directive`, `init`, `prefer_type`, `fr`, `attr`, and 3 more.
- After the front end accepts the source, the testsuite also inspects optimized dumps, so success depends on both parsing and later compiler pipeline behavior.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-fdump-tree-omplower".
- External/runtime symbols referenced from the file: `omp_lib`, `omp_interop_t`, `omp_interop_none`, `omp_interop_fr_t`, `omp_ifr_cuda`, and 7 more.
- The source has language-mode conditionals, so C and C++ front ends do not necessarily take the same parse path.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `interop`, along with clause parsing and semantic checks attached to those directives.
- `dg-final` expectations tie the file into middle-end or dump-verification stages, not just parser acceptance.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- Dump-based checks are brittle against optimization pass refactoring because symbol names and fold shapes may change without user-visible regressions.

## Test/Build Signals
- `dg-additional-options`: "-fdump-tree-omplower"
- `dg-final`: 9 post-pass scan/check directive(s), typically for optimized dump validation.
