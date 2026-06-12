# Research: sources/gcc/fixincludes/tests/base/sys/socket.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `socket.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/sys/socket.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Declarations: `naccept`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__cplusplus`, `_KERNEL`, `_APP32_64BIT_OFF_T`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/sys/socket.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__cplusplus`, `_KERNEL`, `_APP32_64BIT_OFF_T`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `AIX_EXTERNCPP1_CHECK`, `AIX_EXTERNCPP2_CHECK`, `HPUX11_EXTERN_SENDFILE_CHECK`, `HPUX11_EXTERN_SENDPATH_CHECK`.
- Because it mirrors a standard or platform header namespace, failures here can propagate into front-end parsing, libc interop, or system-header compatibility during GCC builds and tests.

## Risks
- Several edits exist only to make mixed C/C++ parsing safe; regressions here usually surface as overload resolution or linkage breakage rather than obvious preprocessing failures.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/sys/socket.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `AIX_EXTERNCPP1_CHECK`, `AIX_EXTERNCPP2_CHECK`, `HPUX11_EXTERN_SENDFILE_CHECK`, `HPUX11_EXTERN_SENDPATH_CHECK`.
