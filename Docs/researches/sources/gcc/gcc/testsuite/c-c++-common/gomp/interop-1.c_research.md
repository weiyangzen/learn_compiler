# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/interop-1.c

## Purpose
Validates OpenMP `interop` parsing and semantic checks, especially handle typing, modifiers, and `prefer_type` selector handling. In this file the main surface area is `interop`, `assume`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Enum types: `omp_interop_t`, `omp_interop_fr_t`.
- OpenMP/runtime APIs mentioned: `omp_lib`, `omp_interop_t`, `omp_interop_none`, `omp_interop_fr_t`, `omp_ifr_cuda`, and 7 more.
- OpenMP directive heads exercised: `interop`, `assume`.

## Control Flow
- No top-level function body was detected; the file acts as a declaration- or pragma-only parser test.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-std=c23"  { target c.
- External/runtime symbols referenced from the file: `omp_lib`, `omp_interop_t`, `omp_interop_none`, `omp_interop_fr_t`, `omp_ifr_cuda`, and 7 more.
- The source has language-mode conditionals, so C and C++ front ends do not necessarily take the same parse path.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `interop`, `assume`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-do`: compile { target { c || c++11
- `dg-additional-options`: "-std=c23"  { target c
- `dg-error` appears 20 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
- `dg-warning` appears 5 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
