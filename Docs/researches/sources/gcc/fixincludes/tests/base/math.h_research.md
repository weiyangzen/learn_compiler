# Research: sources/gcc/fixincludes/tests/base/math.h

## Purpose
This is one of the broadest `fixincludes` math fixtures. It collects platform-specific repairs for floating-point macros, inline semantics, broken conditional logic, and C99 classification helpers in vendor `math.h` variants.

## Important APIs/Data Structures
- Macros: `FP_NORMAL`, `FP_ZERO`, `FP_INFINITE`, `FP_SUBNORMAL`, `FP_NAN`, `_DINFINITY`, `_SINFINITY`, `_SQNAN`
- Declarations: `abs`, `class`
- Types/data: `typedef struct exception t_math_exception;`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__cplusplus`, `_INCLUDE_HPUX_SOURCE`, `__STRICT_ANSI__`, `_XOPEN_SOURCE`, `_C99`, `__FLT_EVAL_METHOD__`.

## Dependencies
- Direct includes: `<architecture/ppc/math.h>`.
- The semantic source of truth is the original fixture `fixinc/tests/inc/math.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__cplusplus`, `_INCLUDE_HPUX_SOURCE`, `__STRICT_ANSI__`, `_XOPEN_SOURCE`, `_C99`, `__FLT_EVAL_METHOD__`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `BROKEN_CABS_CHECK`, `DARWIN_9_LONG_DOUBLE_FUNCS_2_CHECK`, `DARWIN_FLT_EVAL_METHOD_CHECK`, `HPPA_HPUX_FP_MACROS_CHECK`, `HPUX11_CPP_POW_INLINE_CHECK`, `HPUX_MATH_CONSTEXPR_CHECK`, `HPUX11_FABSF_CHECK`, `HPUX8_BOGUS_INLINES_CHECK`, and additional related checks.
- Because it mirrors a standard or platform header namespace, failures here can propagate into front-end parsing, libc interop, or system-header compatibility during GCC builds and tests.

## Risks
- Some fragments intentionally preserve malformed or suspicious vendor syntax so the fix rule can detect and rewrite it; that means the fixture is not a trustworthy standalone header implementation.
- Several edits exist only to make mixed C/C++ parsing safe; regressions here usually surface as overload resolution or linkage breakage rather than obvious preprocessing failures.
- Inline-semantics fixes are compiler-version-sensitive, so stale assumptions about GNU inline rules can quietly change ABI or duplicate-definition behavior.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/math.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `BROKEN_CABS_CHECK`, `DARWIN_9_LONG_DOUBLE_FUNCS_2_CHECK`, `DARWIN_FLT_EVAL_METHOD_CHECK`, `HPPA_HPUX_FP_MACROS_CHECK`, `HPUX11_CPP_POW_INLINE_CHECK`, `HPUX_MATH_CONSTEXPR_CHECK`, `HPUX11_FABSF_CHECK`, `HPUX8_BOGUS_INLINES_CHECK`, and additional related checks.
