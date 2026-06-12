# Research: sources/gcc/fixincludes/tests/base/stdlib.h

## Purpose
This fixture aggregates many historic `stdlib` repairs, mainly around vendor-specific prototypes, alternate symbol names, and incorrect function signatures. It is used as expected output for multiple `fixincludes` transforms.

## Important APIs/Data Structures
- Declarations: `malloc`, `realloc`, `calloc`, `valloc`, `strtof`, `strtold`, `abort`, `free`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__GNUG__`, `_PROTOTYPES`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/stdlib.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__GNUG__`, `_PROTOTYPES`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `AIX_STDLIB_MALLOC_CHECK`, `AIX_STDLIB_REALLOC_CHECK`, `AIX_STDLIB_CALLOC_CHECK`, `AIX_STDLIB_VALLOC_CHECK`, `AIX_STDLIB_VEC_MALLOC_CHECK`, `AIX_STDLIB_VEC_CALLOC_CHECK`, `AIX_STRTOF_CONST_CHECK`, `HPUX11_ABS_CHECK`, and additional related checks.
- Because it mirrors a standard or platform header namespace, failures here can propagate into front-end parsing, libc interop, or system-header compatibility during GCC builds and tests.

## Risks
- Some fragments intentionally preserve malformed or suspicious vendor syntax so the fix rule can detect and rewrite it; that means the fixture is not a trustworthy standalone header implementation.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/stdlib.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `AIX_STDLIB_MALLOC_CHECK`, `AIX_STDLIB_REALLOC_CHECK`, `AIX_STDLIB_CALLOC_CHECK`, `AIX_STDLIB_VALLOC_CHECK`, `AIX_STDLIB_VEC_MALLOC_CHECK`, `AIX_STDLIB_VEC_CALLOC_CHECK`, `AIX_STRTOF_CONST_CHECK`, `HPUX11_ABS_CHECK`, and additional related checks.
