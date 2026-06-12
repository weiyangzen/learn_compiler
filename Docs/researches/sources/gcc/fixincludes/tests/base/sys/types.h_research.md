# Research: sources/gcc/fixincludes/tests/base/sys/types.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `types.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/sys/types.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `_GCC_PTRDIFF_T`, `_GCC_SIZE_T`, `_GCC_WCHAR_T`
- Types/data: `typedef struct __physadr_s { random stuff } *	physadr_t;`, `typedef __PTRDIFF_TYPE__ ptrdiff_t;`, `typedef __SIZE_TYPE__ size_t;`, `typedef __WCHAR_TYPE__ wchar_t;`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__cplusplus`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/sys/types.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__cplusplus`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `AIX_PHYSADR_T_CHECK`, `GNU_TYPES_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- Several edits exist only to make mixed C/C++ parsing safe; regressions here usually surface as overload resolution or linkage breakage rather than obvious preprocessing failures.
- Integer limit and typedef fixes encode target-model assumptions such as word size or LP64 layout; wrong values would compile cleanly but skew ABI expectations.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/sys/types.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `AIX_PHYSADR_T_CHECK`, `GNU_TYPES_CHECK`.
