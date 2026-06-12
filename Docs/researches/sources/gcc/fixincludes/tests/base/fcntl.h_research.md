# Research: sources/gcc/fixincludes/tests/base/fcntl.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `fcntl.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/fcntl.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `FIXINC_WRAP_FCNTL_H_AIX_EXTERNC`
- Declarations: `open`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- An outer wrapper macro prevents duplicate inclusion of the transformed content before the inner repair-specific blocks run.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__cplusplus`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/fcntl.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__cplusplus`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `AAB_AIX_FCNTL_CHECK`, `VXWORKS_POSIX_OPEN_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- Several edits exist only to make mixed C/C++ parsing safe; regressions here usually surface as overload resolution or linkage breakage rather than obvious preprocessing failures.
- Inline-semantics fixes are compiler-version-sensitive, so stale assumptions about GNU inline rules can quietly change ABI or duplicate-definition behavior.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/fcntl.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `AAB_AIX_FCNTL_CHECK`, `VXWORKS_POSIX_OPEN_CHECK`.
