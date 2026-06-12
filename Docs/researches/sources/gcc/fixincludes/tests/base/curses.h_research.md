# Research: sources/gcc/fixincludes/tests/base/curses.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `curses.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/curses.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `NULL`, `bool`
- Types/data: `typedef unsigned int	bool 	;`, `struct term;`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__cplusplus`, `__GNUG__`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/curses.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__cplusplus`, `__GNUG__`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `AIX_NULL_CHECK`, `AVOID_BOOL_DEFINE_CHECK`, `AVOID_BOOL_TYPE_CHECK`, `BAD_STRUCT_TERM_CHECK`, `VOID_NULL_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- Some fragments intentionally preserve malformed or suspicious vendor syntax so the fix rule can detect and rewrite it; that means the fixture is not a trustworthy standalone header implementation.
- Several edits exist only to make mixed C/C++ parsing safe; regressions here usually surface as overload resolution or linkage breakage rather than obvious preprocessing failures.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/curses.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `AIX_NULL_CHECK`, `AVOID_BOOL_DEFINE_CHECK`, `AVOID_BOOL_TYPE_CHECK`, `BAD_STRUCT_TERM_CHECK`, `VOID_NULL_CHECK`.
