# Research: sources/gcc/fixincludes/tests/base/ia64/sys/getppdp.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `getppdp.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/ia64/sys/getppdp.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- The interesting public surface is the preprocessor gating itself: `HPUX_SPU_INFO_CHECK`.

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `_KERNEL`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/ia64/sys/getppdp.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `_KERNEL`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `HPUX_SPU_INFO_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- The main risk is drift between this expected-output fixture and the real fix rule: if either side changes without the other, `fixincludes` regressions may be masked or reported late.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/ia64/sys/getppdp.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `HPUX_SPU_INFO_CHECK`.
