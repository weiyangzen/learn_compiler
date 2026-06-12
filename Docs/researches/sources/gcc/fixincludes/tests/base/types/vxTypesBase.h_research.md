# Research: sources/gcc/fixincludes/tests/base/types/vxTypesBase.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `vxTypesBase.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/types/vxTypesBase.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `_GCC_SIZE_T`, `_GCC_PTRDIFF_T`, `_GCC_WCHAR_T`
- Types/data: `typedef unsigned int size_t;`, `typedef long ptrdiff_t;`, `typedef unsigned short wchar_t;`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__cplusplus`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/types/vxTypesBase.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__cplusplus`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `VXWORKS_GCC_PROBLEM_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- Some fragments intentionally preserve malformed or suspicious vendor syntax so the fix rule can detect and rewrite it; that means the fixture is not a trustworthy standalone header implementation.
- Several edits exist only to make mixed C/C++ parsing safe; regressions here usually surface as overload resolution or linkage breakage rather than obvious preprocessing failures.
- Integer limit and typedef fixes encode target-model assumptions such as word size or LP64 layout; wrong values would compile cleanly but skew ABI expectations.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/types/vxTypesBase.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `VXWORKS_GCC_PROBLEM_CHECK`.
