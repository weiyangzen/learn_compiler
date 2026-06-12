# Research: sources/gcc/fixincludes/tests/base/stdint-aix.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `stdint-aix.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/stdint-aix.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `UINT8_MAX`, `UINT16_MAX`, `INTPTR_MIN`, `INTPTR_MAX`, `UINTPTR_MAX`, `PTRDIFF_MIN`, `PTRDIFF_MAX`, `SIZE_MAX`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Beyond the repair checks, there are few internal decision points; most content is emitted linearly once its block is selected.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/stdint-aix.h` plus the `fixincludes` rule that rewrites it.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `AIX_STDINT_1_CHECK`, `AIX_STDINT_2_CHECK`, `AIX_STDINT_3_CHECK`, `AIX_STDINT_4_CHECK`, `AIX_STDINT_5_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- Integer limit and typedef fixes encode target-model assumptions such as word size or LP64 layout; wrong values would compile cleanly but skew ABI expectations.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/stdint-aix.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `AIX_STDINT_1_CHECK`, `AIX_STDINT_2_CHECK`, `AIX_STDINT_3_CHECK`, `AIX_STDINT_4_CHECK`, `AIX_STDINT_5_CHECK`.
