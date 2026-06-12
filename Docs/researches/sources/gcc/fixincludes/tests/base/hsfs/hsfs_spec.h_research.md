# Research: sources/gcc/fixincludes/tests/base/hsfs/hsfs_spec.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `hsfs_spec.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/hsfs/hsfs_spec.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- The interesting public surface is the preprocessor gating itself: `SUN_BOGUS_IFDEF_CHECK`.

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Beyond the repair checks, there are few internal decision points; most content is emitted linearly once its block is selected.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/hsfs/hsfs_spec.h` plus the `fixincludes` rule that rewrites it.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `SUN_BOGUS_IFDEF_CHECK`.
- Its main integration value is as a narrow sentinel for one transformation class, making regressions easier to localize to a single fix rule.

## Risks
- Some fragments intentionally preserve malformed or suspicious vendor syntax so the fix rule can detect and rewrite it; that means the fixture is not a trustworthy standalone header implementation.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/hsfs/hsfs_spec.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `SUN_BOGUS_IFDEF_CHECK`.
