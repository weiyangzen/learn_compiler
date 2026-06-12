# Research: sources/gcc/fixincludes/tests/base/stdio.h

## Purpose
This fixture captures many `stdio`-related header rewrites that `fixincludes` has to preserve across vendor C libraries. It acts as a dense expected-output sample for prototype, varargs, asm-label, and wrapper-header fixes.

## Important APIs/Data Structures
- Macros: `FIXINC_WRAP_STDIO_H_STDIO_STDARG_H`, `__need___va_list`, `_BSD_STRING`, `_BSD_STRINGX`, `_iob`
- Declarations: `getopt`, `vfscanf`, `snprintf`, `vsnprintf`, `vsscanf`, `printf`, `fread`, `fclose`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- An outer wrapper macro prevents duplicate inclusion of the transformed content before the inner repair-specific blocks run.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__cplusplus`.

## Dependencies
- Direct includes: `<stdarg.h>`.
- The semantic source of truth is the original fixture `fixinc/tests/inc/stdio.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__cplusplus`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `AAB_AIX_STDIO_CHECK`, `AIX_STDIO_INLINE_CHECK`, `ALPHA_GETOPT_CHECK`, `BSD_STDIO_ATTRS_CONFLICT_CHECK`, `APPLE_LOCAL_STDIO_FN_DEPRECATION_CHECK`, `HPUX10_STDIO_DECLARATIONS_CHECK`, `HPUX11_SNPRINTF_CHECK`, `HPUX11_VSNPRINTF_CHECK`, and additional related checks.
- Because it mirrors a standard or platform header namespace, failures here can propagate into front-end parsing, libc interop, or system-header compatibility during GCC builds and tests.

## Risks
- Some fragments intentionally preserve malformed or suspicious vendor syntax so the fix rule can detect and rewrite it; that means the fixture is not a trustworthy standalone header implementation.
- Several edits exist only to make mixed C/C++ parsing safe; regressions here usually surface as overload resolution or linkage breakage rather than obvious preprocessing failures.
- Inline-semantics fixes are compiler-version-sensitive, so stale assumptions about GNU inline rules can quietly change ABI or duplicate-definition behavior.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/stdio.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `AAB_AIX_STDIO_CHECK`, `AIX_STDIO_INLINE_CHECK`, `ALPHA_GETOPT_CHECK`, `BSD_STDIO_ATTRS_CONFLICT_CHECK`, `APPLE_LOCAL_STDIO_FN_DEPRECATION_CHECK`, `HPUX10_STDIO_DECLARATIONS_CHECK`, `HPUX11_SNPRINTF_CHECK`, `HPUX11_VSNPRINTF_CHECK`, and additional related checks.
