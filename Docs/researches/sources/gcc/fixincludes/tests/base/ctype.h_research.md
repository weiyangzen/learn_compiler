# Research: sources/gcc/fixincludes/tests/base/ctype.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `ctype.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/ctype.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `FIXINC_WRAP_CTYPE_H_AIX_EXTERNC`, `_toupper`, `isalpha`
- Declarations: `__tolower`, `__toupper`, `_isalnum`, `_isalpha`, `_iscntrl`, `_isdigit`, `_isgraph`, `_islower`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- An outer wrapper macro prevents duplicate inclusion of the transformed content before the inner repair-specific blocks run.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__cplusplus`, `_PROTOTYPES`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/ctype.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__cplusplus`, `_PROTOTYPES`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `AIX_EXTERNC_CHECK`, `HPUX10_CTYPE_DECLARATIONS1_CHECK`, `HPUX10_CTYPE_DECLARATIONS2_CHECK`, `HPUX_CTYPE_MACROS_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- Several edits exist only to make mixed C/C++ parsing safe; regressions here usually surface as overload resolution or linkage breakage rather than obvious preprocessing failures.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/ctype.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `AIX_EXTERNC_CHECK`, `HPUX10_CTYPE_DECLARATIONS1_CHECK`, `HPUX10_CTYPE_DECLARATIONS2_CHECK`, `HPUX_CTYPE_MACROS_CHECK`.
