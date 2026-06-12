# Research: sources/gcc/fixincludes/tests/base/stdint-hpux11.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `stdint-hpux11.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/stdint-hpux11.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `PTRDIFF_MAX`, `PTRDIFF_MIN`, `INTPTR_MAX`, `INTPTR_MIN`, `UINTPTR_MAX`, `SIZE_MAX`, `INT8_C`, `UINT8_C`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `_C99`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/stdint-hpux11.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `_C99`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `HPUX_C99_INTPTR_CHECK`, `HPUX_C99_INTTYPES2_CHECK`, `HPUX_STDINT_LEAST_FAST_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- Integer limit and typedef fixes encode target-model assumptions such as word size or LP64 layout; wrong values would compile cleanly but skew ABI expectations.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/stdint-hpux11.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `HPUX_C99_INTPTR_CHECK`, `HPUX_C99_INTTYPES2_CHECK`, `HPUX_STDINT_LEAST_FAST_CHECK`.
