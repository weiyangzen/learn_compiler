# Research: sources/gcc/fixincludes/tests/base/sys/stat.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `stat.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/sys/stat.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `__INCstath`
- Declarations: `fchmod`, `mkdir`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__GNUC_GNU_INLINE__`, `_C99`.

## Dependencies
- Direct includes: `</dev/null> /* ULONG */`, `<types/vxTypesOld.h>`.
- The semantic source of truth is the original fixture `fixinc/tests/inc/sys/stat.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__GNUC_GNU_INLINE__`, `_C99`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `GLIBC_C99_INLINE_2_CHECK`, `RS6000_FCHMOD_CHECK`, `VXWORKS_POSIX_MKDIR_CHECK`, `VXWORKS_NEEDS_VXWORKS_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- Inline-semantics fixes are compiler-version-sensitive, so stale assumptions about GNU inline rules can quietly change ABI or duplicate-definition behavior.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/sys/stat.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `GLIBC_C99_INLINE_2_CHECK`, `RS6000_FCHMOD_CHECK`, `VXWORKS_POSIX_MKDIR_CHECK`, `VXWORKS_NEEDS_VXWORKS_CHECK`.
