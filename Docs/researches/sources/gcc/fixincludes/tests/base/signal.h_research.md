# Research: sources/gcc/fixincludes/tests/base/signal.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `signal.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/signal.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `_SIGINLINE`
- Declarations: `__attribute__`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `_C99`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/signal.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `_C99`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `NETBSD_C99_INLINE_1_CHECK`, `NETBSD_C99_INLINE_2_CHECK`.
- Because it mirrors a standard or platform header namespace, failures here can propagate into front-end parsing, libc interop, or system-header compatibility during GCC builds and tests.

## Risks
- Inline-semantics fixes are compiler-version-sensitive, so stale assumptions about GNU inline rules can quietly change ABI or duplicate-definition behavior.
- These declarations sit on low-level ABI boundaries, so even small signature or macro mismatches can break runtime behavior across libc, kernel, or threading layers.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/signal.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `NETBSD_C99_INLINE_1_CHECK`, `NETBSD_C99_INLINE_2_CHECK`.
